# Database Schema Design Patterns

## Table of Contents
1. [Universal Columns](#universal-columns)
2. [Supabase-Specific Patterns](#supabase-specific-patterns)
3. [Common Schema Patterns](#common-schema-patterns)
4. [Relationship Patterns](#relationship-patterns)
5. [Index Strategy](#index-strategy)
6. [RLS Policy Templates](#rls-policy-templates)
7. [Migration Best Practices](#migration-best-practices)

---

## Universal Columns

Every table should include these base columns:

```sql
id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
created_at timestamptz NOT NULL DEFAULT now(),
updated_at timestamptz NOT NULL DEFAULT now(),
deleted_at timestamptz NULL  -- soft delete (optional)
```

Add an auto-update trigger for `updated_at`:
```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at
  BEFORE UPDATE ON [table_name]
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at();
```

---

## Supabase-Specific Patterns

### Auth Integration
```sql
-- User profile extending Supabase auth
CREATE TABLE profiles (
  id uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email text NOT NULL,
  full_name text,
  avatar_url text,
  role text NOT NULL DEFAULT 'user' CHECK (role IN ('user', 'admin', 'super_admin')),
  settings jsonb DEFAULT '{}',
  onboarding_completed boolean DEFAULT false,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Auto-create profile on signup
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, email, full_name)
  VALUES (NEW.id, NEW.email, NEW.raw_user_meta_data->>'full_name');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION handle_new_user();
```

### Storage Buckets
```sql
-- Common bucket setup
INSERT INTO storage.buckets (id, name, public)
VALUES
  ('avatars', 'avatars', true),
  ('documents', 'documents', false),
  ('exports', 'exports', false);
```

### Edge Function Invocation
```sql
-- Call edge function from trigger
CREATE OR REPLACE FUNCTION notify_on_insert()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM net.http_post(
    url := 'https://[project].supabase.co/functions/v1/notify',
    body := json_build_object('record', row_to_json(NEW))::text
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## Common Schema Patterns

### Multi-Tenant (Team-Based)
```sql
CREATE TABLE organizations (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL,
  slug text UNIQUE NOT NULL,
  plan text DEFAULT 'free',
  settings jsonb DEFAULT '{}',
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE organization_members (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  role text NOT NULL DEFAULT 'member' CHECK (role IN ('owner', 'admin', 'member', 'viewer')),
  invited_at timestamptz NOT NULL DEFAULT now(),
  accepted_at timestamptz,
  UNIQUE(org_id, user_id)
);
```

### Tags / Labels (Polymorphic)
```sql
CREATE TABLE tags (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES auth.users(id),
  name text NOT NULL,
  color text DEFAULT '#6B7280',
  UNIQUE(user_id, name)
);

CREATE TABLE taggables (
  tag_id uuid NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  taggable_id uuid NOT NULL,
  taggable_type text NOT NULL, -- 'task', 'project', 'contact'
  PRIMARY KEY (tag_id, taggable_id, taggable_type)
);
```

### Activity Log / Audit Trail
```sql
CREATE TABLE activity_logs (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES auth.users(id),
  action text NOT NULL, -- 'created', 'updated', 'deleted', 'viewed'
  resource_type text NOT NULL, -- 'task', 'project', 'invoice'
  resource_id uuid NOT NULL,
  metadata jsonb DEFAULT '{}', -- changed fields, old/new values
  ip_address inet,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_activity_logs_resource
  ON activity_logs(resource_type, resource_id);
CREATE INDEX idx_activity_logs_user
  ON activity_logs(user_id, created_at DESC);
```

### Notifications
```sql
CREATE TABLE notifications (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  type text NOT NULL, -- 'info', 'warning', 'action', 'mention'
  title text NOT NULL,
  body text,
  action_url text,
  read_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_notifications_user_unread
  ON notifications(user_id, created_at DESC)
  WHERE read_at IS NULL;
```

### Settings (Key-Value per User)
```sql
-- Simple approach: JSONB on profiles
-- Complex approach: separate table
CREATE TABLE user_settings (
  user_id uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  theme text DEFAULT 'system', -- 'light', 'dark', 'system'
  language text DEFAULT 'tr',
  currency text DEFAULT 'TRY',
  timezone text DEFAULT 'Europe/Istanbul',
  notifications jsonb DEFAULT '{"email": true, "push": true, "sms": false}',
  preferences jsonb DEFAULT '{}'
);
```

### File Attachments
```sql
CREATE TABLE attachments (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES auth.users(id),
  attachable_type text NOT NULL, -- 'task', 'message', 'invoice'
  attachable_id uuid NOT NULL,
  file_name text NOT NULL,
  file_size bigint NOT NULL,
  mime_type text NOT NULL,
  storage_path text NOT NULL, -- Supabase storage path
  thumbnail_path text,
  created_at timestamptz NOT NULL DEFAULT now()
);
```

### Recurring Events / Subscriptions
```sql
CREATE TABLE recurring_rules (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  frequency text NOT NULL CHECK (frequency IN ('daily', 'weekly', 'monthly', 'yearly')),
  interval_count int NOT NULL DEFAULT 1,
  days_of_week int[], -- 0=Sun, 1=Mon, ..., 6=Sat
  day_of_month int,
  start_date date NOT NULL,
  end_date date,
  timezone text NOT NULL DEFAULT 'UTC'
);
```

---

## Relationship Patterns

### One-to-Many
```sql
-- Projects have many tasks
CREATE TABLE tasks (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id uuid NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  -- ON DELETE CASCADE: tasks deleted when project deleted
  -- ON DELETE SET NULL: tasks orphaned (use for optional relations)
  ...
);
```

### Many-to-Many
```sql
-- Projects have many members, users belong to many projects
CREATE TABLE project_members (
  project_id uuid NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  role text DEFAULT 'member',
  joined_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (project_id, user_id)
);
```

### Self-Referential (Tree)
```sql
-- Categories with parent/child hierarchy
CREATE TABLE categories (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  parent_id uuid REFERENCES categories(id) ON DELETE CASCADE,
  name text NOT NULL,
  depth int NOT NULL DEFAULT 0,
  path text NOT NULL DEFAULT '', -- materialized path: '/parent/child/grandchild'
  sort_order int NOT NULL DEFAULT 0
);
```

---

## Index Strategy

| Pattern | When to Use | Example |
|---------|------------|---------|
| B-tree (default) | Equality, range, sorting | `CREATE INDEX idx ON t(col)` |
| Partial index | Frequent filter on subset | `WHERE deleted_at IS NULL` |
| Composite | Multi-column queries | `(user_id, created_at DESC)` |
| GIN | JSONB, array, full-text | `USING GIN (metadata)` |
| Unique | Enforce uniqueness | `UNIQUE(org_id, slug)` |

**Rules of thumb:**
- Index every foreign key column
- Index columns in WHERE clauses of frequent queries
- Index columns used in ORDER BY with LIMIT
- Don't over-index — each index slows writes
- Use EXPLAIN ANALYZE to verify index usage

---

## RLS Policy Templates

### User-Owned Resources
```sql
ALTER TABLE [table] ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own data"
  ON [table] FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can insert own data"
  ON [table] FOR INSERT
  WITH CHECK (user_id = auth.uid());

CREATE POLICY "Users can update own data"
  ON [table] FOR UPDATE
  USING (user_id = auth.uid())
  WITH CHECK (user_id = auth.uid());

CREATE POLICY "Users can delete own data"
  ON [table] FOR DELETE
  USING (user_id = auth.uid());
```

### Team-Shared Resources
```sql
CREATE POLICY "Team members can view"
  ON [table] FOR SELECT
  USING (
    org_id IN (
      SELECT org_id FROM organization_members
      WHERE user_id = auth.uid()
    )
  );

CREATE POLICY "Admins can modify"
  ON [table] FOR ALL
  USING (
    org_id IN (
      SELECT org_id FROM organization_members
      WHERE user_id = auth.uid()
      AND role IN ('owner', 'admin')
    )
  );
```

### Public Read, Auth Write
```sql
CREATE POLICY "Anyone can view" ON [table]
  FOR SELECT USING (true);

CREATE POLICY "Auth users can create" ON [table]
  FOR INSERT WITH CHECK (auth.uid() IS NOT NULL);
```

---

## Migration Best Practices

1. **One migration per change** — don't bundle unrelated changes
2. **Idempotent** — use `IF NOT EXISTS`, `IF EXISTS`
3. **Reversible** — always write the down migration
4. **Data-safe** — never DROP columns in production without first deploying code that doesn't use them
5. **Sequential naming** — `001_create_users.sql`, `002_add_projects.sql`

```sql
-- Migration template
-- 00X_description.sql

-- UP
CREATE TABLE IF NOT EXISTS [table] (
  ...
);

-- DOWN (in separate file or comment)
-- DROP TABLE IF EXISTS [table];
```
