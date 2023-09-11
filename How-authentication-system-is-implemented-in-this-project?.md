# Manual Configuration for authentication in next.js project.
This method is used when the next.js project is already created and we need to add authentication afterward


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


# Create Sign up functionality
To allow user to create their own account we will need to create a sign up functionality.

## 1. Create Sign Up page.

Sign up page path in project : **app/(auth)/sign-up/page.tsx**

Sign up page path in url : **website-address/sign-up**

```
"use client"
// Form Event is used to accept event generated on submit of the form
// usestate is used to display errors
import { FormEvent, useState } from "react"; 

// AuthForm is a component that contains the form.
import AuthForm from "../AuthForm";

// createClientComponentClient is used to create supabase client
// and this supabase client sends the form fields to supabase server
// to sign up the user.
import { createClientComponentClient } from '@supabase/auth-helpers-nextjs'


// useRouter is used to create router which is used to redirect the 
// user to verify page. To inform user about need for verification.
import { useRouter } from "next/navigation"



export default function SignUp() {
  const [error, setError] = useState('');
  const supabase = createClientComponentClient();
  const router = useRouter();

  const handleSubmit = async (ev: FormEvent, email: string, password: string) => {
    ev.preventDefault();

    const {error} = await supabase.auth.signUp({
      email,
      password,
      options: {
        emailRedirectTo: `${location.origin}/api/auth/callback`,
      },
    })

    if(error) {
      setError(error.message);
    }

    if(!error) {
      router.push('/verify');
    }
  }

  return (
    <main className="flex flex-col items-center bg-gray-100 pb-48">
      <h2 className=" text-2xl py-16 text-primary-default font-semibold">
        Sign Up
      </h2>

      <AuthForm handleSubmit= {handleSubmit} />
      {error && (
        <div className="error">
          {error}
        </div>
      )}
    </main>
  )
}

```