# Настройка Supabase

1. Зарегистрируйся на https://supabase.com
2. Создай новый проект
3. В Settings > API скопируй:
   - Project URL
   - anon/public key
4. Замени в index.html supabaseUrl и supabaseKey
5. В SQL Editor выполни:

```sql
-- Таблица лотов
create table lots (
  id uuid default uuid_generate_v4() primary key,
  user_id uuid references auth.users not null,
  title text not null,
  description text,
  price integer not null,
  created_at timestamp default now()
);

-- RLS
alter table lots enable row level security;

create policy "Users can view all lots" on lots for select using (true);
create policy "Users can insert own lots" on lots for insert with check (auth.uid() = user_id);
```

6. В Authentication включи Email/Password.
