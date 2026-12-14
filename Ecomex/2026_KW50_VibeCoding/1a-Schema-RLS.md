# HaushaltsKasse – Teilprompt 1a: Schema + RLS
Reihenfolge: **Zuerst ausführen**
Änderungen v5: Design-Tokens auf MatchLife-Stil (Bordeaux-Lila + Orange-Gold) aktualisiert

```
## Ziel
Erstelle ein neues React + TypeScript Projekt mit Supabase.

## Tech Stack
- React + TypeScript
- Supabase (Auth + PostgreSQL)
- Tailwind CSS + ShadCN UI
- Mobile-first, Mindestbreite 375px

## Design Tokens
Speichere in tailwind.config.ts als custom colors:
  primary:  #8B1558   (Bordeaux-Lila – Hauptfarbe)
  accent:   #F5A500   (Orange-Gold – Akzentfarbe)
  success:  #22c55e   (Grün)
  danger:   #ef4444   (Rot)
  muted:    #9ca3af   (Grau)
  surface:  #fafafa   (Seitenhintergrund)
  card:     #ffffff   (Card-Hintergrund)

## Supabase: Tabellen erstellen

CREATE TABLE profiles (
  id uuid PRIMARY KEY REFERENCES auth.users(id),
  username text UNIQUE NOT NULL CHECK (username ~ '^[a-z0-9-]{3,20}$'),
  display_name text NOT NULL CHECK (char_length(display_name) BETWEEN 1 AND 30),
  avatar_color text NOT NULL,
  internal_email text NOT NULL,
  created_at timestamptz DEFAULT now()
);

CREATE TABLE households (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL CHECK (char_length(name) BETWEEN 1 AND 50),
  created_by uuid REFERENCES profiles(id),
  created_at timestamptz DEFAULT now()
);

CREATE TABLE household_members (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  household_id uuid NOT NULL REFERENCES households(id),
  profile_id uuid NOT NULL REFERENCES profiles(id),
  role text NOT NULL CHECK (role IN ('owner','member')),
  joined_at timestamptz DEFAULT now(),
  UNIQUE(household_id, profile_id)
);

CREATE TABLE categories (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  household_id uuid NOT NULL REFERENCES households(id),
  name text NOT NULL,
  icon text NOT NULL,
  color text NOT NULL,
  sort_order integer NOT NULL
);

CREATE TABLE transactions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  household_id uuid NOT NULL REFERENCES households(id),
  category_id uuid NOT NULL REFERENCES categories(id),
  paid_by_profile_id uuid NOT NULL REFERENCES profiles(id),
  description text NOT NULL CHECK (char_length(description) BETWEEN 1 AND 80),
  amount numeric(10,2) NOT NULL CHECK (amount > 0 AND amount < 1000000),
  date date NOT NULL,
  is_shared boolean NOT NULL DEFAULT false,
  created_at timestamptz DEFAULT now()
);

CREATE TABLE transaction_splits (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  transaction_id uuid NOT NULL REFERENCES transactions(id),
  profile_id uuid NOT NULL REFERENCES profiles(id),
  amount_owed numeric(10,2) NOT NULL,
  is_settled boolean NOT NULL DEFAULT false,
  settled_at timestamptz NULL
);

CREATE TABLE budgets (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  household_id uuid NOT NULL REFERENCES households(id),
  category_id uuid NOT NULL REFERENCES categories(id),
  month text NOT NULL CHECK (month ~ '^\d{4}-\d{2}$'),
  limit_amount numeric(10,2) NOT NULL CHECK (limit_amount > 0),
  UNIQUE(household_id, category_id, month)
);

## Supabase: Hilfsfunktion gegen RLS-Rekursion
-- Diese Funktion wird von allen RLS-Policies verwendet.
-- SECURITY DEFINER verhindert rekursive Policy-Auswertung auf household_members.

CREATE OR REPLACE FUNCTION get_my_household_ids()
RETURNS SETOF uuid
LANGUAGE sql
SECURITY DEFINER
STABLE
AS $$
  SELECT household_id FROM household_members WHERE profile_id = auth.uid()
$$;

## Supabase: Row Level Security (RLS)

-- profiles: alle eingeloggten Nutzer dürfen alle Profile lesen (für Einladungssuche)
-- aber nur das eigene Profil anlegen und ändern
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
CREATE POLICY "profiles_select_all" ON profiles
  FOR SELECT USING (auth.uid() IS NOT NULL);
CREATE POLICY "profiles_update_own" ON profiles
  FOR UPDATE USING (auth.uid() = id);
CREATE POLICY "profiles_insert_own" ON profiles
  FOR INSERT WITH CHECK (auth.uid() = id);

-- households: nur Mitglieder des Haushalts
ALTER TABLE households ENABLE ROW LEVEL SECURITY;
CREATE POLICY "households_member_select" ON households
  FOR SELECT USING (id IN (SELECT get_my_household_ids()));
CREATE POLICY "households_owner_update" ON households
  FOR UPDATE USING (
    id IN (
      SELECT household_id FROM household_members
      WHERE profile_id = auth.uid() AND role = 'owner'
    )
  );
CREATE POLICY "households_insert" ON households
  FOR INSERT WITH CHECK (auth.uid() = created_by);

-- household_members: Security Definer Function vermeidet Rekursion
ALTER TABLE household_members ENABLE ROW LEVEL SECURITY;
CREATE POLICY "members_select" ON household_members
  FOR SELECT USING (household_id IN (SELECT get_my_household_ids()));
-- Nur Owner darf neue Mitglieder hinzufügen.
-- Ausnahme: eigener erster Eintrag (beim Haushalt erstellen, role='owner').
-- Sicherheit: der eigene Eintrag ist nur erlaubt wenn noch kein household existiert
-- (created_by = auth.uid() geprüft über households-Tabelle).
CREATE POLICY "members_insert_owner_only" ON household_members
  FOR INSERT WITH CHECK (
    -- Owner fügt weiteres Mitglied hinzu:
    household_id IN (
      SELECT household_id FROM household_members
      WHERE profile_id = auth.uid() AND role = 'owner'
    )
    OR
    -- Nutzer legt seinen eigenen Owner-Eintrag beim Haushalt-Erstellen an:
    (
      auth.uid() = profile_id
      AND role = 'owner'
      AND household_id IN (
        SELECT id FROM households WHERE created_by = auth.uid()
      )
    )
  );

-- categories: nur Mitglieder des Haushalts
ALTER TABLE categories ENABLE ROW LEVEL SECURITY;
CREATE POLICY "categories_member_access" ON categories
  FOR ALL USING (household_id IN (SELECT get_my_household_ids()));

-- transactions: nur Mitglieder des Haushalts
ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "transactions_member_access" ON transactions
  FOR ALL USING (household_id IN (SELECT get_my_household_ids()));

-- transaction_splits: über transactions auf Haushalt prüfen
ALTER TABLE transaction_splits ENABLE ROW LEVEL SECURITY;
CREATE POLICY "splits_member_access" ON transaction_splits
  FOR ALL USING (
    transaction_id IN (
      SELECT t.id FROM transactions t
      WHERE t.household_id IN (SELECT get_my_household_ids())
    )
  );

-- budgets: nur Mitglieder des Haushalts
ALTER TABLE budgets ENABLE ROW LEVEL SECURITY;
CREATE POLICY "budgets_member_access" ON budgets
  FOR ALL USING (household_id IN (SELECT get_my_household_ids()));

## Ergebnis
Zeige nach dem Setup nur eine leere weiße Seite mit Text "HaushaltsKasse – Setup OK".
Baue noch keine UI-Komponenten oder Seiten.
```
