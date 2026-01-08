# Email & Communication Production-Level Skills Guide

> **Last Updated:** January 2026  
> Essential email skills for AI SaaS user engagement and notifications

---

## Table of Contents

1. [Resend Setup](#resend-setup)
2. [React Email Templates](#react-email-templates)
3. [Transactional Emails](#transactional-emails)
4. [Production Best Practices](#production-best-practices)

---

## Resend Setup

### Installation

```bash
npm install resend react-email @react-email/components
```

### Configuration

```typescript
// lib/resend.ts
import { Resend } from 'resend'

if (!process.env.RESEND_API_KEY) {
  throw new Error('RESEND_API_KEY is not set')
}

export const resend = new Resend(process.env.RESEND_API_KEY)
```

---

## React Email Templates

### Welcome Email

```typescript
// emails/welcome.tsx
import {
  Body,
  Button,
  Container,
  Head,
  Heading,
  Html,
  Preview,
  Section,
  Text,
} from '@react-email/components'

interface WelcomeEmailProps {
  username: string
}

export function WelcomeEmail({ username }: WelcomeEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Welcome to our platform!</Preview>
      <Body style={main}>
        <Container style={container}>
          <Heading style={h1}>Welcome, {username}!</Heading>
          <Text style={text}>
            Thanks for joining us. We're excited to have you on board.
          </Text>
          <Section style={buttonContainer}>
            <Button style={button} href="https://yourapp.com/dashboard">
              Get Started
            </Button>
          </Section>
        </Container>
      </Body>
    </Html>
  )
}

const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Ubuntu,sans-serif',
}

const container = {
  backgroundColor: '#ffffff',
  margin: '0 auto',
  padding: '20px 0 48px',
  marginBottom: '64px',
}

const h1 = {
  color: '#333',
  fontSize: '24px',
  fontWeight: 'bold',
  margin: '40px 0',
  padding: '0',
}

const text = {
  color: '#333',
  fontSize: '16px',
  lineHeight: '26px',
}

const buttonContainer = {
  padding: '27px 0 27px',
}

const button = {
  backgroundColor: '#5469d4',
  borderRadius: '4px',
  color: '#fff',
  fontSize: '16px',
  textDecoration: 'none',
  textAlign: 'center' as const,
  display: 'block',
  width: '100%',
  padding: '12px',
}
```

### Password Reset Email

```typescript
// emails/password-reset.tsx
import {
  Body,
  Button,
  Container,
  Head,
  Heading,
  Html,
  Preview,
  Section,
  Text,
} from '@react-email/components'

interface PasswordResetEmailProps {
  username: string
  resetLink: string
}

export function PasswordResetEmail({ username, resetLink }: PasswordResetEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Reset your password</Preview>
      <Body style={main}>
        <Container style={container}>
          <Heading style={h1}>Password Reset</Heading>
          <Text style={text}>
            Hi {username}, you requested to reset your password.
          </Text>
          <Section style={buttonContainer}>
            <Button style={button} href={resetLink}>
              Reset Password
            </Button>
          </Section>
          <Text style={text}>
            This link will expire in 1 hour. If you didn't request this, please ignore this email.
          </Text>
        </Container>
      </Body>
    </Html>
  )
}

// ... styles same as above
```

---

## Transactional Emails

### Send Welcome Email

```typescript
// app/api/auth/signup/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { resend } from '@/lib/resend'
import { WelcomeEmail } from '@/emails/welcome'

export async function POST(req: NextRequest) {
  const { email, username } = await req.json()

  // Create user...

  // Send welcome email
  await resend.emails.send({
    from: 'onboarding@yourapp.com',
    to: email,
    subject: 'Welcome to YourApp!',
    react: WelcomeEmail({ username }),
  })

  return NextResponse.json({ success: true })
}
```

### Send Password Reset

```typescript
// app/api/auth/forgot-password/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { resend } from '@/lib/resend'
import { PasswordResetEmail } from '@/emails/password-reset'

export async function POST(req: NextRequest) {
  const { email } = await req.json()

  // Generate reset token
  const resetToken = generateResetToken()
  const resetLink = `${process.env.NEXT_PUBLIC_APP_URL}/reset-password?token=${resetToken}`

  // Send email
  await resend.emails.send({
    from: 'security@yourapp.com',
    to: email,
    subject: 'Reset Your Password',
    react: PasswordResetEmail({
      username: user.username,
      resetLink,
    }),
  })

  return NextResponse.json({ success: true })
}
```

### Subscription Confirmation

```typescript
// emails/subscription-confirmed.tsx
export function SubscriptionConfirmedEmail({
  username,
  planName,
  amount,
}: {
  username: string
  planName: string
  amount: number
}) {
  return (
    <Html>
      <Head />
      <Preview>Subscription Confirmed</Preview>
      <Body style={main}>
        <Container style={container}>
          <Heading style={h1}>Subscription Confirmed!</Heading>
          <Text style={text}>
            Hi {username}, your subscription to {planName} has been confirmed.
          </Text>
          <Text style={text}>
            Amount: ${amount}/month
          </Text>
          <Section style={buttonContainer}>
            <Button style={button} href="https://yourapp.com/billing">
              Manage Subscription
            </Button>
          </Section>
        </Container>
      </Body>
    </Html>
  )
}
```

---

## Production Best Practices

### Email Authentication

```bash
# Configure SPF, DKIM, DMARC in Resend Dashboard
# Add these DNS records to your domain:

# SPF
TXT @ "v=spf1 include:resend.com ~all"

# DKIM (provided by Resend)
TXT resend._domainkey "v=DKIM1; k=rsa; p=..."

# DMARC
TXT _dmarc "v=DMARC1; p=quarantine; rua=mailto:dmarc@yourapp.com"
```

### Error Handling

```typescript
// lib/send-email.ts
import { resend } from './resend'
import { logger } from './logger'

export async function sendEmail({
  to,
  subject,
  react,
}: {
  to: string
  subject: string
  react: React.ReactElement
}) {
  try {
    const { data, error } = await resend.emails.send({
      from: 'noreply@yourapp.com',
      to,
      subject,
      react,
    })

    if (error) {
      logger.error('Email send failed', { error, to, subject })
      throw error
    }

    logger.info('Email sent successfully', { to, subject, id: data?.id })
    return data
  } catch (error) {
    logger.error('Email send error', { error, to, subject })
    throw error
  }
}
```

### Rate Limiting

```typescript
// Prevent email spam
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(5, '1 h'), // 5 emails per hour
})

export async function sendEmailWithRateLimit(email: string, emailData: any) {
  const { success } = await ratelimit.limit(email)

  if (!success) {
    throw new Error('Email rate limit exceeded')
  }

  return sendEmail(emailData)
}
```

### Testing Emails Locally

```bash
# Preview emails in development
npm run email:dev

# This starts a local server at http://localhost:3000
# showing all your email templates
```

```typescript
// package.json
{
  "scripts": {
    "email:dev": "email dev"
  }
}
```

---

## Additional Resources

- [Resend Documentation](https://resend.com/docs)
- [React Email Documentation](https://react.email)
- [Email Authentication Guide](https://resend.com/docs/dashboard/domains/authentication)

---

> **Note:** Always test emails before sending to production. Use Resend's test mode for development.
