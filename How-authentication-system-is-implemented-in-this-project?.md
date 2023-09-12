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
// user to the verify page. 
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

## 2. Create AuthForm.tsx

AuthForm component is created for form that will take email and password as input and run handleSubmit function onSubmit event.

```

"use client"

import { FormEvent, useState } from "react"

// css styles
import styles from './AuthForm.module.css'


export default function AuthForm({ handleSubmit} : {handleSubmit(ev: FormEvent, email: string, password: string): void}) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  return (
    <form 
      onSubmit={(ev) => handleSubmit(ev, email, password)}
      className={styles.form}  
    >
      <label className={styles.label}>
        <span>
          Email:
        </span>
        <input 
          type="email"
          onChange={(e) => setEmail(e.target.value)}
          value={email}
          required
        />
      </label>
      <label className={styles.label}>
        <span>Password</span>
        <input 
          type="password" 
          onChange={(e) => setPassword(e.target.value)}
          value={password}
          required
        />
      </label>
      <button className="primary-button mt-5">
        Submit
      </button>
    </form>
  )
}


```

## 3. Create AuthForm.module.css

CSS for AuthForm module 

```
.form {
  @apply bg-white p-10 shadow-md flex flex-col 
  items-center justify-center gap-4
}

.label {
  @apply flex flex-col gap-1
}

.label > span {
  @apply text-lg
}

.label > input {
  @apply w-72 bg-gray-100 px-4 py-2
}

```


## 4. Create Verify Page
It informs user on next step for verification

```
export default function Verify() {
  return (
    <main className="text-center pt-10">
      <h2 className=" text-primary-default text-xl font-semibold pb-4">
        Thanks for registering
      </h2>
      <p> Before logging in, you need to verify your email address </p>
    </main>
  )
}


```

## 5. Create callback route for user verification
- Email verification
- Redirection after email verification.
- callback path in the project : **app/(auth)/api/auth/callback/route.ts**
- callback url in the project: **website-address/api/auth/callback**

```

import { NextRequest, NextResponse } from "next/server";
import { createRouteHandlerClient } from "@supabase/auth-helpers-nextjs";
import { cookies } from "next/headers";

export async function GET(request: NextRequest) {
  const requestUrl = new URL(request.url);
  const code = requestUrl.searchParams.get('code');

  if(code) {
    const supabase = createRouteHandlerClient({ cookies })
    await supabase.auth.exchangeCodeForSession(code)
  }

  return NextResponse.redirect(requestUrl.origin);
}


```

# After sign up or log in: 


## 1. Auth Layout

- file location of layout of Auth in project : **app/(auth)/layout.tsx**
- if logged in, redirect to dashboard
- used cookies manually for the server component to get user session.

```

import '../globals.css'
import type { Metadata } from 'next'
import AuthHeader from "@/components/AuthHeader";
import { createServerComponentClient } from '@supabase/auth-helpers-nextjs';
import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';

export const metadata: Metadata = {
  title: 'List Buddy',
  description: 'Create list and share with your buddies',
}

export default async function RootLayout({children,}: {children: React.ReactNode}) {
  const supabase = createServerComponentClient({ cookies });
  const {data} = await supabase.auth.getSession();

  if(data.session) {
    redirect("/");
  }

  return (
    <html lang="en">
      <body>
        <AuthHeader/>
        {children}
      </body>
    </html>
  )
}


```

## 2. Dashboard Layout

- file location of layout of dashboard in project : **app/(dashboard)/layout.tsx**
- if not logged in, redirect to login
- used cookies manually for the server component to get user session.


```

import '../globals.css'
import type { Metadata } from 'next'
import DashboardHeader from '@/components/DashboardHeader'
import { createServerComponentClient } from '@supabase/auth-helpers-nextjs'
import { cookies } from 'next/headers'
import { redirect } from 'next/navigation'

export const metadata: Metadata = {
  title: 'List Buddy',
  description: 'Create list and share with your buddies',
}

export default async function RootLayout({children,}: {children: React.ReactNode}) {
  const supabase = createServerComponentClient({ cookies });
  const {data} = await supabase.auth.getSession();

  if(!data.session) {
    redirect("/login");
  }

  return (
    <html lang="en">
      <body>
        <DashboardHeader user={data.session?.user}/>
      
        {children}
      </body>
    </html>
  )
}


```

## 3. DashboardHeader component
- location of dashboard component : **app/components/DasbhoardHeader.tsx**
- importing User type from superbase to declare type of the user prop
- user object contains numerous information, including user.email which we show in this component

```

import Link from "next/link"
import LogoutButton from "./LogoutButton"
import { User } from "@supabase/supabase-js"

type userType = {
  user: User | undefined
}

export default function DashboardHeader({user}: userType) {
  return (
    <header className=" shadow-sm px-10 py-4">
      <div className="container mx-auto flex flex-row justify-between items-center">
        <Link href={"/"} className="logo">
          List Buddy
        </Link>
        <nav className="nav">
          {user && (
            <div className="flex flex-row items-center gap-10">
              <Link href={"/profile"} className="hidden sm:block">
                {user.email}
              </Link>
              <LogoutButton />
            </div>
          )}

          {!user && (
            <Link href={"/login"}>
              Login
            </Link>
          )}

        </nav>
      </div>
    </header>
  )
}


```

# Create Logout Functionality
To logout a user we will only need to create a button component which allows for user to sign out and call it from header component.

```

"use client"

import { createClientComponentClient } from "@supabase/auth-helpers-nextjs"
import { useRouter } from "next/navigation";


export default function LogoutButton() {
  const router = useRouter();

  const handleLogout = async () => {
    const supabase = createClientComponentClient();
    const {error} = await supabase.auth.signOut();

    if(!error) {
      router.push('/login');
    }

    if(error) {
      console.log(error);
    }

  }

  return (
    <button className="primary-button" onClick={handleLogout}>
      Logout
    </button>
  )
}


```

# Create Login Functionality


To allow user to log in their own account we will need to create a login functionality.

## 1. Create Login Page

Login page path in project : app/(auth)/login/page.tsx

Login page path in url : website-address/login

AuthForm is the same one which is used for sign up. Only the function that is passed to the Authform is for login instead of sign up.

```
"use client"

import { FormEvent, useState } from "react";
import AuthForm from "../AuthForm";
import { createClientComponentClient } from "@supabase/auth-helpers-nextjs";
import { useRouter } from "next/navigation";

export default function SignUp() {
  const [error, setError] = useState('');
  const supabase = createClientComponentClient();
  const router = useRouter();

  const handleSubmit = async (ev: FormEvent, email: string, password: string) => {
    ev.preventDefault();
    setError('');

    const {error} = await supabase.auth.signInWithPassword({
      email,
      password
    })

    if(error) {
      setError(error.message);
    }

    if(!error) {
      router.push("/");
    }

  }

  return (
    <main className="flex flex-col items-center bg-gray-100 pb-48">
      <h2 className=" text-2xl py-16 text-primary-default font-semibold">
        Login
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

# Session refresh

- Sometimes cookie get expired. In the case that user had not logged out we need to maintain session, and that's why a middleware is used

- location of middleware file : app/middleware.ts
 

```

import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
import { NextResponse } from 'next/server'

import type { NextRequest } from 'next/server'

export async function middleware(req: NextRequest) {
  const res = NextResponse.next()
  const supabase = createMiddlewareClient({ req, res })
  await supabase.auth.getSession()
  return res
}

```
