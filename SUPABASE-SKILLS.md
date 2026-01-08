# Supabase Production-Level Skills Guide

> **Last Updated:** January 2026  
> A comprehensive guide to mastering Supabase for production-ready applications

---

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [Database & PostgreSQL](#database--postgresql)
3. [Row Level Security (RLS)](#row-level-security-rls)
4. [Authentication & Authorization](#authentication--authorization)
5. [Storage & File Management](#storage--file-management)
6. [Realtime Features](#realtime-features)
7. [Edge Functions](#edge-functions)
8. [Performance Optimization](#performance-optimization)
9. [Deployment & DevOps](#deployment--devops)
10. [Production Checklist](#production-checklist)

---

## Core Fundamentals

### What is Supabase?

Supabase is an open-source Firebase alternative built on PostgreSQL, providing:
- **PostgreSQL Database** - Full-featured relational database
- **Authentication** - Built-in user management with JWT
- **Storage** - S3-compatible object storage
- **Realtime** - WebSocket-based real-time subscriptions
- **Edge Functions** - Serverless functions at the edge
- **Auto-generated APIs** - RESTful and GraphQL APIs

### Project Structure

```
/supabase
  /migrations           # Database migrations
    20240101000000_initial_schema.sql
    20240102000000_add_rls_policies.sql
  /functions            # Edge Functions
    /hello
      index.ts
    /webhook
      index.ts
  /seed                 # Seed data
    seed.sql
  config.toml           # Supabase configuration
/src
  /lib
    supabase.ts         # Supabase client
    supabase-admin.ts   # Admin client (server-side only)
  /types
    database.types.ts   # Generated TypeScript types
.env.local              # Environment variables
.env.example            # Environment template
```

### Initial Setup

```bash
# Install Supabase CLI
npm install -g supabase

# Initialize Supabase project
supabase init

# Link to remote project
supabase link --project-ref your-project-ref

# Generate TypeScript types
supabase gen types typescript --linked > src/types/database.types.ts

# Start local development
supabase start

# Stop local development
supabase stop
```

### Client Configuration

```typescript
// lib/supabase.ts - Client-side (Browser)
import { createClient } from '@supabase/supabase-js'
import type { Database } from '@/types/database.types'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!

export const supabase = createClient<Database>(supabaseUrl, supabaseAnonKey, {
  auth: {
    persistSession: true,
    autoRefreshToken: true,
    detectSessionInUrl: true,
  },
})
```

```typescript
// lib/supabase-admin.ts - Server-side ONLY
import { createClient } from '@supabase/supabase-js'
import type { Database } from '@/types/database.types'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!
const supabaseServiceKey = process.env.SUPABASE_SERVICE_ROLE_KEY! // NEVER expose this!

export const supabaseAdmin = createClient<Database>(supabaseUrl, supabaseServiceKey, {
  auth: {
    autoRefreshToken: false,
    persistSession: false,
  },
})
```

> [!CAUTION]
> **NEVER** expose the `service_role` key on the client-side. It bypasses Row Level Security and has admin privileges.

---

## Database & PostgreSQL

### Schema Design

```sql
-- migrations/20240101000000_initial_schema.sql

-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Users table (extends auth.users)
CREATE TABLE public.profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  bio TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Posts table
CREATE TABLE public.posts (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  published BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Comments table
CREATE TABLE public.comments (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  post_id UUID REFERENCES public.posts(id) ON DELETE CASCADE NOT NULL,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_posts_user_id ON public.posts(user_id);
CREATE INDEX idx_posts_created_at ON public.posts(created_at DESC);
CREATE INDEX idx_comments_post_id ON public.comments(post_id);
CREATE INDEX idx_comments_user_id ON public.comments(user_id);

-- Updated_at trigger function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply trigger to tables
CREATE TRIGGER update_profiles_updated_at
  BEFORE UPDATE ON public.profiles
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_posts_updated_at
  BEFORE UPDATE ON public.posts
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_comments_updated_at
  BEFORE UPDATE ON public.comments
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

### Database Functions

```sql
-- Custom function to get user's posts with comment count
CREATE OR REPLACE FUNCTION get_user_posts_with_stats(user_uuid UUID)
RETURNS TABLE (
  id UUID,
  title TEXT,
  content TEXT,
  published BOOLEAN,
  created_at TIMESTAMPTZ,
  comment_count BIGINT
) AS $$
BEGIN
  RETURN QUERY
  SELECT 
    p.id,
    p.title,
    p.content,
    p.published,
    p.created_at,
    COUNT(c.id) AS comment_count
  FROM public.posts p
  LEFT JOIN public.comments c ON p.id = c.post_id
  WHERE p.user_id = user_uuid
  GROUP BY p.id, p.title, p.content, p.published, p.created_at
  ORDER BY p.created_at DESC;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### TypeScript Client Usage

```typescript
// CRUD Operations
import { supabase } from '@/lib/supabase'

// Create
async function createPost(title: string, content: string) {
  const { data, error } = await supabase
    .from('posts')
    .insert({ title, content, published: false })
    .select()
    .single()
  
  if (error) throw error
  return data
}

// Read with joins
async function getPostWithComments(postId: string) {
  const { data, error } = await supabase
    .from('posts')
    .select(`
      *,
      profiles:user_id (
        username,
        avatar_url
      ),
      comments (
        id,
        content,
        created_at,
        profiles:user_id (
          username,
          avatar_url
        )
      )
    `)
    .eq('id', postId)
    .single()
  
  if (error) throw error
  return data
}

// Update
async function updatePost(postId: string, updates: { title?: string; content?: string }) {
  const { data, error } = await supabase
    .from('posts')
    .update(updates)
    .eq('id', postId)
    .select()
    .single()
  
  if (error) throw error
  return data
}

// Delete
async function deletePost(postId: string) {
  const { error } = await supabase
    .from('posts')
    .delete()
    .eq('id', postId)
  
  if (error) throw error
}

// Pagination
async function getPosts(page: number = 0, pageSize: number = 10) {
  const from = page * pageSize
  const to = from + pageSize - 1
  
  const { data, error, count } = await supabase
    .from('posts')
    .select('*, profiles:user_id(username, avatar_url)', { count: 'exact' })
    .eq('published', true)
    .order('created_at', { ascending: false })
    .range(from, to)
  
  if (error) throw error
  return { data, count }
}

// Call custom function
async function getUserPostsWithStats(userId: string) {
  const { data, error } = await supabase
    .rpc('get_user_posts_with_stats', { user_uuid: userId })
  
  if (error) throw error
  return data
}
```

---

## Row Level Security (RLS)

> [!IMPORTANT]
> RLS is the cornerstone of Supabase security. Always enable RLS on tables containing user data.

### Understanding RLS

Row Level Security allows you to define policies that restrict which rows users can access based on their authentication status and role.

**Key Concepts:**
- **Policies** - SQL rules that determine row access
- **`auth.uid()`** - Returns the current user's UUID
- **`auth.jwt()`** - Returns the current user's JWT claims
- **Security Definer** - Functions that run with elevated privileges

### Basic RLS Policies

```sql
-- migrations/20240102000000_add_rls_policies.sql

-- Enable RLS on all tables
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.comments ENABLE ROW LEVEL SECURITY;

-- Profiles policies
CREATE POLICY "Public profiles are viewable by everyone"
  ON public.profiles FOR SELECT
  USING (true);

CREATE POLICY "Users can insert their own profile"
  ON public.profiles FOR INSERT
  WITH CHECK (auth.uid() = id);

CREATE POLICY "Users can update their own profile"
  ON public.profiles FOR UPDATE
  USING (auth.uid() = id)
  WITH CHECK (auth.uid() = id);

-- Posts policies
CREATE POLICY "Published posts are viewable by everyone"
  ON public.posts FOR SELECT
  USING (published = true OR auth.uid() = user_id);

CREATE POLICY "Users can create their own posts"
  ON public.posts FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update their own posts"
  ON public.posts FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete their own posts"
  ON public.posts FOR DELETE
  USING (auth.uid() = user_id);

-- Comments policies
CREATE POLICY "Comments are viewable by everyone"
  ON public.comments FOR SELECT
  USING (true);

CREATE POLICY "Authenticated users can create comments"
  ON public.comments FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update their own comments"
  ON public.comments FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete their own comments"
  ON public.comments FOR DELETE
  USING (auth.uid() = user_id);
```

### Advanced RLS Patterns

**Multi-tenancy with Organizations:**

```sql
-- Organizations table
CREATE TABLE public.organizations (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Organization members
CREATE TABLE public.organization_members (
  organization_id UUID REFERENCES public.organizations(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('owner', 'admin', 'member')),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (organization_id, user_id)
);

-- Projects table with organization ownership
CREATE TABLE public.projects (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  organization_id UUID REFERENCES public.organizations(id) ON DELETE CASCADE NOT NULL,
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable RLS
ALTER TABLE public.organizations ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.organization_members ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.projects ENABLE ROW LEVEL SECURITY;

-- Helper function to check organization membership
CREATE OR REPLACE FUNCTION is_organization_member(org_id UUID)
RETURNS BOOLEAN AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM public.organization_members
    WHERE organization_id = org_id
    AND user_id = auth.uid()
  );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Organizations policies
CREATE POLICY "Users can view organizations they belong to"
  ON public.organizations FOR SELECT
  USING (is_organization_member(id));

-- Projects policies
CREATE POLICY "Organization members can view projects"
  ON public.projects FOR SELECT
  USING (is_organization_member(organization_id));

CREATE POLICY "Organization admins can create projects"
  ON public.projects FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM public.organization_members
      WHERE organization_id = projects.organization_id
      AND user_id = auth.uid()
      AND role IN ('owner', 'admin')
    )
  );
```

### RLS Performance Optimization

> [!TIP]
> Always index columns used in RLS policies for optimal performance.

```sql
-- Index columns used in RLS policies
CREATE INDEX idx_posts_user_id ON public.posts(user_id);
CREATE INDEX idx_posts_published ON public.posts(published);
CREATE INDEX idx_organization_members_user_id ON public.organization_members(user_id);
CREATE INDEX idx_organization_members_org_id ON public.organization_members(organization_id);

-- Optimize auth.uid() calls by wrapping in SELECT
-- BEFORE (slow - auth.uid() called for each row)
CREATE POLICY "slow_policy"
  ON public.posts FOR SELECT
  USING (user_id = auth.uid());

-- AFTER (fast - auth.uid() called once)
CREATE POLICY "fast_policy"
  ON public.posts FOR SELECT
  USING (user_id = (SELECT auth.uid()));

-- Use EXISTS instead of IN for membership checks
-- BEFORE (slower)
CREATE POLICY "slow_membership"
  ON public.projects FOR SELECT
  USING (
    organization_id IN (
      SELECT organization_id FROM public.organization_members
      WHERE user_id = auth.uid()
    )
  );

-- AFTER (faster)
CREATE POLICY "fast_membership"
  ON public.projects FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM public.organization_members
      WHERE organization_id = projects.organization_id
      AND user_id = auth.uid()
    )
  );
```

---

## Authentication & Authorization

### Email/Password Authentication

```typescript
// Sign up
async function signUp(email: string, password: string, metadata?: object) {
  const { data, error } = await supabase.auth.signUp({
    email,
    password,
    options: {
      data: metadata, // User metadata
      emailRedirectTo: `${window.location.origin}/auth/callback`,
    },
  })
  
  if (error) throw error
  return data
}

// Sign in
async function signIn(email: string, password: string) {
  const { data, error } = await supabase.auth.signInWithPassword({
    email,
    password,
  })
  
  if (error) throw error
  return data
}

// Sign out
async function signOut() {
  const { error } = await supabase.auth.signOut()
  if (error) throw error
}

// Get current user
async function getCurrentUser() {
  const { data: { user }, error } = await supabase.auth.getUser()
  if (error) throw error
  return user
}

// Get session
async function getSession() {
  const { data: { session }, error } = await supabase.auth.getSession()
  if (error) throw error
  return session
}
```

### OAuth Providers

```typescript
// Sign in with Google
async function signInWithGoogle() {
  const { data, error } = await supabase.auth.signInWithOAuth({
    provider: 'google',
    options: {
      redirectTo: `${window.location.origin}/auth/callback`,
      queryParams: {
        access_type: 'offline',
        prompt: 'consent',
      },
    },
  })
  
  if (error) throw error
  return data
}

// Sign in with GitHub
async function signInWithGitHub() {
  const { data, error } = await supabase.auth.signInWithOAuth({
    provider: 'github',
    options: {
      redirectTo: `${window.location.origin}/auth/callback`,
    },
  })
  
  if (error) throw error
  return data
}
```

### Magic Link Authentication

```typescript
// Send magic link
async function sendMagicLink(email: string) {
  const { data, error } = await supabase.auth.signInWithOtp({
    email,
    options: {
      emailRedirectTo: `${window.location.origin}/auth/callback`,
    },
  })
  
  if (error) throw error
  return data
}

// Verify OTP
async function verifyOTP(email: string, token: string) {
  const { data, error } = await supabase.auth.verifyOtp({
    email,
    token,
    type: 'email',
  })
  
  if (error) throw error
  return data
}
```

### Multi-Factor Authentication (MFA)

```typescript
// Enroll MFA
async function enrollMFA() {
  const { data, error } = await supabase.auth.mfa.enroll({
    factorType: 'totp',
  })
  
  if (error) throw error
  
  // data contains QR code and secret
  return data
}

// Verify MFA enrollment
async function verifyMFAEnrollment(factorId: string, code: string) {
  const { data, error } = await supabase.auth.mfa.challengeAndVerify({
    factorId,
    code,
  })
  
  if (error) throw error
  return data
}

// Challenge MFA
async function challengeMFA(factorId: string) {
  const { data, error } = await supabase.auth.mfa.challenge({
    factorId,
  })
  
  if (error) throw error
  return data
}

// Verify MFA challenge
async function verifyMFAChallenge(factorId: string, challengeId: string, code: string) {
  const { data, error } = await supabase.auth.mfa.verify({
    factorId,
    challengeId,
    code,
  })
  
  if (error) throw error
  return data
}
```

### Auth State Management (React)

```typescript
// hooks/useAuth.ts
import { useEffect, useState } from 'react'
import { User, Session } from '@supabase/supabase-js'
import { supabase } from '@/lib/supabase'

export function useAuth() {
  const [user, setUser] = useState<User | null>(null)
  const [session, setSession] = useState<Session | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    // Get initial session
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session)
      setUser(session?.user ?? null)
      setLoading(false)
    })

    // Listen for auth changes
    const {
      data: { subscription },
    } = supabase.auth.onAuthStateChange((_event, session) => {
      setSession(session)
      setUser(session?.user ?? null)
      setLoading(false)
    })

    return () => subscription.unsubscribe()
  }, [])

  return { user, session, loading }
}
```

### Server-Side Auth (Next.js)

```typescript
// middleware.ts
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export async function middleware(req: NextRequest) {
  const res = NextResponse.next()
  const supabase = createMiddlewareClient({ req, res })

  const {
    data: { session },
  } = await supabase.auth.getSession()

  // Protect routes
  if (!session && req.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', req.url))
  }

  return res
}

export const config = {
  matcher: ['/dashboard/:path*'],
}
```

---

## Storage & File Management

### Bucket Configuration

```sql
-- Create storage buckets
INSERT INTO storage.buckets (id, name, public)
VALUES 
  ('avatars', 'avatars', true),
  ('documents', 'documents', false);

-- Storage policies for avatars (public bucket)
CREATE POLICY "Avatar images are publicly accessible"
  ON storage.objects FOR SELECT
  USING (bucket_id = 'avatars');

CREATE POLICY "Authenticated users can upload avatars"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'avatars'
    AND auth.role() = 'authenticated'
  );

CREATE POLICY "Users can update their own avatars"
  ON storage.objects FOR UPDATE
  USING (
    bucket_id = 'avatars'
    AND auth.uid()::text = (storage.foldername(name))[1]
  );

CREATE POLICY "Users can delete their own avatars"
  ON storage.objects FOR DELETE
  USING (
    bucket_id = 'avatars'
    AND auth.uid()::text = (storage.foldername(name))[1]
  );

-- Storage policies for documents (private bucket)
CREATE POLICY "Users can view their own documents"
  ON storage.objects FOR SELECT
  USING (
    bucket_id = 'documents'
    AND auth.uid()::text = (storage.foldername(name))[1]
  );

CREATE POLICY "Users can upload their own documents"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'documents'
    AND auth.uid()::text = (storage.foldername(name))[1]
  );
```

### File Upload & Download

```typescript
// Upload file
async function uploadFile(
  bucket: string,
  path: string,
  file: File,
  options?: { cacheControl?: string; upsert?: boolean }
) {
  const { data, error } = await supabase.storage
    .from(bucket)
    .upload(path, file, {
      cacheControl: options?.cacheControl || '3600',
      upsert: options?.upsert || false,
    })
  
  if (error) throw error
  return data
}

// Upload avatar with user-specific path
async function uploadAvatar(userId: string, file: File) {
  const fileExt = file.name.split('.').pop()
  const fileName = `${userId}/avatar.${fileExt}`
  
  const { data, error } = await supabase.storage
    .from('avatars')
    .upload(fileName, file, {
      cacheControl: '3600',
      upsert: true, // Replace existing avatar
    })
  
  if (error) throw error
  
  // Get public URL
  const { data: { publicUrl } } = supabase.storage
    .from('avatars')
    .getPublicUrl(fileName)
  
  return publicUrl
}

// Download file
async function downloadFile(bucket: string, path: string) {
  const { data, error } = await supabase.storage
    .from(bucket)
    .download(path)
  
  if (error) throw error
  return data
}

// Get public URL
function getPublicUrl(bucket: string, path: string) {
  const { data } = supabase.storage
    .from(bucket)
    .getPublicUrl(path)
  
  return data.publicUrl
}

// Create signed URL (for private files)
async function createSignedUrl(
  bucket: string,
  path: string,
  expiresIn: number = 3600
) {
  const { data, error } = await supabase.storage
    .from(bucket)
    .createSignedUrl(path, expiresIn)
  
  if (error) throw error
  return data.signedUrl
}

// List files
async function listFiles(bucket: string, folder?: string) {
  const { data, error } = await supabase.storage
    .from(bucket)
    .list(folder, {
      limit: 100,
      offset: 0,
      sortBy: { column: 'name', order: 'asc' },
    })
  
  if (error) throw error
  return data
}

// Delete file
async function deleteFile(bucket: string, paths: string[]) {
  const { data, error } = await supabase.storage
    .from(bucket)
    .remove(paths)
  
  if (error) throw error
  return data
}
```

### Image Transformation

```typescript
// Get transformed image URL
function getTransformedImageUrl(
  bucket: string,
  path: string,
  options: {
    width?: number
    height?: number
    quality?: number
    format?: 'origin' | 'webp'
  }
) {
  const { data } = supabase.storage
    .from(bucket)
    .getPublicUrl(path, {
      transform: {
        width: options.width,
        height: options.height,
        quality: options.quality || 80,
        format: options.format || 'webp',
      },
    })
  
  return data.publicUrl
}

// Example: Get thumbnail
const thumbnailUrl = getTransformedImageUrl('avatars', 'user-id/avatar.jpg', {
  width: 200,
  height: 200,
  quality: 80,
  format: 'webp',
})
```

---

## Realtime Features

### Realtime Subscriptions

```typescript
// Subscribe to table changes
const channel = supabase
  .channel('posts-channel')
  .on(
    'postgres_changes',
    {
      event: '*', // 'INSERT' | 'UPDATE' | 'DELETE' | '*'
      schema: 'public',
      table: 'posts',
    },
    (payload) => {
      console.log('Change received!', payload)
      // Handle the change
    }
  )
  .subscribe()

// Unsubscribe
channel.unsubscribe()

// Subscribe to specific row
const postChannel = supabase
  .channel('post-123')
  .on(
    'postgres_changes',
    {
      event: 'UPDATE',
      schema: 'public',
      table: 'posts',
      filter: 'id=eq.123',
    },
    (payload) => {
      console.log('Post updated!', payload)
    }
  )
  .subscribe()
```

### Presence (Track Online Users)

```typescript
// Track user presence
const presenceChannel = supabase.channel('room-1')

// Subscribe to presence
presenceChannel
  .on('presence', { event: 'sync' }, () => {
    const state = presenceChannel.presenceState()
    console.log('Online users:', state)
  })
  .on('presence', { event: 'join' }, ({ key, newPresences }) => {
    console.log('User joined:', newPresences)
  })
  .on('presence', { event: 'leave' }, ({ key, leftPresences }) => {
    console.log('User left:', leftPresences)
  })
  .subscribe(async (status) => {
    if (status === 'SUBSCRIBED') {
      // Track current user
      await presenceChannel.track({
        user_id: user.id,
        online_at: new Date().toISOString(),
      })
    }
  })

// Untrack presence
await presenceChannel.untrack()
```

### Broadcast (Send Messages)

```typescript
// Broadcast messages to all clients
const broadcastChannel = supabase.channel('chat-room')

// Listen for broadcasts
broadcastChannel
  .on('broadcast', { event: 'message' }, (payload) => {
    console.log('Message received:', payload)
  })
  .subscribe()

// Send broadcast
await broadcastChannel.send({
  type: 'broadcast',
  event: 'message',
  payload: {
    user_id: user.id,
    message: 'Hello everyone!',
    timestamp: new Date().toISOString(),
  },
})
```

### Realtime React Hook

```typescript
// hooks/useRealtimeSubscription.ts
import { useEffect, useState } from 'react'
import { supabase } from '@/lib/supabase'
import type { RealtimeChannel } from '@supabase/supabase-js'

export function useRealtimeSubscription<T>(
  table: string,
  filter?: string
) {
  const [data, setData] = useState<T[]>([])
  const [channel, setChannel] = useState<RealtimeChannel | null>(null)

  useEffect(() => {
    const newChannel = supabase
      .channel(`${table}-changes`)
      .on(
        'postgres_changes',
        {
          event: '*',
          schema: 'public',
          table,
          filter,
        },
        (payload) => {
          if (payload.eventType === 'INSERT') {
            setData((current) => [...current, payload.new as T])
          } else if (payload.eventType === 'UPDATE') {
            setData((current) =>
              current.map((item: any) =>
                item.id === payload.new.id ? (payload.new as T) : item
              )
            )
          } else if (payload.eventType === 'DELETE') {
            setData((current) =>
              current.filter((item: any) => item.id !== payload.old.id)
            )
          }
        }
      )
      .subscribe()

    setChannel(newChannel)

    return () => {
      newChannel.unsubscribe()
    }
  }, [table, filter])

  return { data, channel }
}

// Usage
function PostsList() {
  const { data: posts } = useRealtimeSubscription<Post>('posts')
  
  return (
    <div>
      {posts.map((post) => (
        <div key={post.id}>{post.title}</div>
      ))}
    </div>
  )
}
```

---

## Edge Functions

### Creating Edge Functions

```bash
# Create new Edge Function
supabase functions new hello

# Serve locally
supabase functions serve

# Deploy to production
supabase functions deploy hello

# View logs
supabase functions logs hello
```

### Basic Edge Function

```typescript
// supabase/functions/hello/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'

serve(async (req) => {
  const { name } = await req.json()
  
  const data = {
    message: `Hello ${name}!`,
  }

  return new Response(
    JSON.stringify(data),
    { headers: { 'Content-Type': 'application/json' } },
  )
})
```

### Edge Function with Database Access

```typescript
// supabase/functions/create-post/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  try {
    // Create Supabase client with user's JWT
    const supabaseClient = createClient(
      Deno.env.get('SUPABASE_URL') ?? '',
      Deno.env.get('SUPABASE_ANON_KEY') ?? '',
      {
        global: {
          headers: { Authorization: req.headers.get('Authorization')! },
        },
      }
    )

    // Get user
    const {
      data: { user },
    } = await supabaseClient.auth.getUser()

    if (!user) {
      return new Response(
        JSON.stringify({ error: 'Unauthorized' }),
        { status: 401, headers: { 'Content-Type': 'application/json' } }
      )
    }

    // Parse request body
    const { title, content } = await req.json()

    // Insert post
    const { data, error } = await supabaseClient
      .from('posts')
      .insert({ title, content, user_id: user.id })
      .select()
      .single()

    if (error) throw error

    return new Response(
      JSON.stringify(data),
      { headers: { 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { status: 500, headers: { 'Content-Type': 'application/json' } }
    )
  }
})
```

### Webhook Handler

```typescript
// supabase/functions/stripe-webhook/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import Stripe from 'https://esm.sh/stripe@11.1.0?target=deno'

const stripe = new Stripe(Deno.env.get('STRIPE_SECRET_KEY') || '', {
  apiVersion: '2022-11-15',
  httpClient: Stripe.createFetchHttpClient(),
})

const webhookSecret = Deno.env.get('STRIPE_WEBHOOK_SECRET')!

serve(async (req) => {
  const signature = req.headers.get('Stripe-Signature')!
  const body = await req.text()

  try {
    const event = await stripe.webhooks.constructEventAsync(
      body,
      signature,
      webhookSecret
    )

    switch (event.type) {
      case 'checkout.session.completed':
        const session = event.data.object
        // Handle successful payment
        console.log('Payment successful:', session.id)
        break
      
      case 'customer.subscription.updated':
        const subscription = event.data.object
        // Handle subscription update
        console.log('Subscription updated:', subscription.id)
        break
    }

    return new Response(
      JSON.stringify({ received: true }),
      { headers: { 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { status: 400, headers: { 'Content-Type': 'application/json' } }
    )
  }
})
```

### Calling Edge Functions from Client

```typescript
// Invoke Edge Function
async function invokeEdgeFunction(functionName: string, body: object) {
  const { data, error } = await supabase.functions.invoke(functionName, {
    body,
  })
  
  if (error) throw error
  return data
}

// Example usage
const result = await invokeEdgeFunction('hello', { name: 'World' })
console.log(result.message) // "Hello World!"
```

---

## Performance Optimization

### Database Optimization

```sql
-- Add indexes for frequently queried columns
CREATE INDEX idx_posts_user_id ON public.posts(user_id);
CREATE INDEX idx_posts_created_at ON public.posts(created_at DESC);
CREATE INDEX idx_posts_published ON public.posts(published) WHERE published = true;

-- Composite indexes for common queries
CREATE INDEX idx_posts_user_published ON public.posts(user_id, published);

-- Full-text search index
CREATE INDEX idx_posts_search ON public.posts USING GIN (to_tsvector('english', title || ' ' || content));

-- Analyze query performance
EXPLAIN ANALYZE
SELECT * FROM public.posts
WHERE user_id = 'some-uuid'
AND published = true
ORDER BY created_at DESC
LIMIT 10;
```

### Query Optimization

```typescript
// ❌ BAD: N+1 query problem
const { data: posts } = await supabase.from('posts').select('*')

for (const post of posts) {
  const { data: user } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', post.user_id)
    .single()
}

// ✅ GOOD: Use joins
const { data: posts } = await supabase
  .from('posts')
  .select(`
    *,
    profiles:user_id (
      username,
      avatar_url
    )
  `)

// ❌ BAD: Fetching unnecessary data
const { data } = await supabase.from('posts').select('*')

// ✅ GOOD: Select only needed columns
const { data } = await supabase
  .from('posts')
  .select('id, title, created_at')

// ✅ GOOD: Use pagination
const { data, count } = await supabase
  .from('posts')
  .select('*', { count: 'exact' })
  .range(0, 9) // First 10 items
```

### Connection Pooling

Supabase automatically handles connection pooling, but you can optimize it:

```typescript
// For serverless environments, use connection pooling
const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!
const supabaseKey = process.env.SUPABASE_SERVICE_ROLE_KEY!

// Use pooler connection string for serverless
const poolerUrl = supabaseUrl.replace(
  'supabase.co',
  'pooler.supabase.com'
)

export const supabaseAdmin = createClient(poolerUrl, supabaseKey)
```

### Caching Strategies

```typescript
// Client-side caching with React Query
import { useQuery } from '@tanstack/react-query'

function usePosts() {
  return useQuery({
    queryKey: ['posts'],
    queryFn: async () => {
      const { data, error } = await supabase
        .from('posts')
        .select('*')
        .order('created_at', { ascending: false })
      
      if (error) throw error
      return data
    },
    staleTime: 5 * 60 * 1000, // 5 minutes
    cacheTime: 10 * 60 * 1000, // 10 minutes
  })
}

// Server-side caching with Next.js
export async function getStaticProps() {
  const { data: posts } = await supabase
    .from('posts')
    .select('*')
    .eq('published', true)
  
  return {
    props: { posts },
    revalidate: 60, // Revalidate every 60 seconds
  }
}
```

---

## Deployment & DevOps

### Environment Management

```bash
# .env.local (Development)
NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-local-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-local-service-key

# .env.production (Production)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-prod-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-prod-service-key
```

### Database Migrations

```bash
# Create migration
supabase migration new add_profiles_table

# Apply migrations locally
supabase db reset

# Push migrations to production
supabase db push

# Pull remote schema
supabase db pull
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Supabase CLI
        uses: supabase/setup-cli@v1
        with:
          version: latest
      
      - name: Link Supabase project
        run: supabase link --project-ref ${{ secrets.SUPABASE_PROJECT_REF }}
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
      
      - name: Run migrations
        run: supabase db push
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
      
      - name: Deploy Edge Functions
        run: supabase functions deploy
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
```

### Backup & Recovery

```bash
# Enable Point-in-Time Recovery (PITR)
# Available on Pro plan and above

# Create manual backup
supabase db dump -f backup.sql

# Restore from backup
psql -h db.your-project.supabase.co -U postgres -d postgres -f backup.sql
```

### Monitoring

```typescript
// Enable performance monitoring
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    persistSession: true,
  },
  global: {
    headers: {
      'x-client-info': 'my-app@1.0.0',
    },
  },
})

// Log slow queries
supabase
  .from('posts')
  .select('*')
  .then((result) => {
    console.log('Query time:', result.data)
  })
```

---

## Production Checklist

### Pre-Deployment

- [ ] **Security**
  - [ ] RLS enabled on all user-facing tables
  - [ ] RLS policies tested for all user roles
  - [ ] `service_role` key never exposed on client
  - [ ] API keys rotated if compromised
  - [ ] MFA enabled for organization members
  - [ ] Email verification enabled
  - [ ] Strong password policies enforced

- [ ] **Database**
  - [ ] Indexes on frequently queried columns
  - [ ] Indexes on RLS policy columns
  - [ ] Foreign key constraints in place
  - [ ] Migrations tested in staging
  - [ ] Backup strategy configured
  - [ ] PITR enabled (Pro plan+)

- [ ] **Performance**
  - [ ] Queries optimized (no N+1 problems)
  - [ ] Connection pooling configured
  - [ ] Pagination implemented
  - [ ] Unnecessary data fetching eliminated
  - [ ] RLS policies optimized

- [ ] **Storage**
  - [ ] Storage policies configured
  - [ ] File size limits enforced
  - [ ] File type restrictions in place
  - [ ] Public/private buckets properly configured

- [ ] **Edge Functions**
  - [ ] Environment variables configured
  - [ ] Error handling implemented
  - [ ] Secrets managed securely
  - [ ] Functions tested locally

### Post-Deployment

- [ ] **Monitoring**
  - [ ] Database performance monitored
  - [ ] API usage tracked
  - [ ] Error logs reviewed
  - [ ] Slow queries identified

- [ ] **Testing**
  - [ ] Authentication flows tested
  - [ ] RLS policies verified
  - [ ] Realtime subscriptions working
  - [ ] Edge Functions responding

- [ ] **Documentation**
  - [ ] Schema documented
  - [ ] API endpoints documented
  - [ ] Deployment process documented
  - [ ] Rollback procedures tested

---

## Additional Resources

### Official Documentation
- [Supabase Documentation](https://supabase.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Supabase CLI Reference](https://supabase.com/docs/reference/cli)

### Learning Resources
- [Supabase Tutorials](https://supabase.com/docs/guides)
- [Supabase Examples](https://github.com/supabase/supabase/tree/master/examples)
- [Supabase YouTube Channel](https://www.youtube.com/@Supabase)

### Community
- [Supabase Discord](https://discord.supabase.com)
- [Supabase GitHub Discussions](https://github.com/supabase/supabase/discussions)
- [r/Supabase on Reddit](https://reddit.com/r/Supabase)

---

## Version History

- **v1.0** (January 2026) - Initial production-level skills guide
  - PostgreSQL database patterns
  - Row Level Security best practices
  - Authentication & authorization
  - Realtime features
  - Edge Functions
  - Performance optimization
  - Deployment strategies

---

> **Note:** This guide is based on Supabase as of January 2026. Always refer to the [official documentation](https://supabase.com/docs) for the most up-to-date information.
