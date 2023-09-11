_**Manual Configuration for authentication in next.js proejct.**_


## 1. Install two libraries related to supabase
- auth-helpers-nextjs
- supabase-js

```

npm install @supabase/auth-helpers-nextjs @supabase/supabase-js

```

## 2. Create a ".env.local" file with following values

```
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key

```

Retrieve your project's URL and anon key from your [API settings](https://supabase.com/dashboard/project/_/settings/api)

and replace "your-supabase-url" and "your-supabase-anon-key" in ".env.local" file with the retrieved values.
