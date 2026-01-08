# Stripe Payments Production-Level Skills Guide

> **Last Updated:** January 2026  
> A comprehensive guide to mastering Stripe payment integration for production-ready applications

---

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [Setup & Configuration](#setup--configuration)
3. [Payment Methods](#payment-methods)
4. [Checkout Integration](#checkout-integration)
5. [Subscriptions & Billing](#subscriptions--billing)
6. [Webhooks](#webhooks)
7. [Security & Compliance](#security--compliance)
8. [Testing](#testing)
9. [Production Deployment](#production-deployment)
10. [Production Checklist](#production-checklist)

---

## Core Fundamentals

### What is Stripe?

Stripe is a complete payment platform that enables businesses to accept payments, manage subscriptions, and handle complex financial operations.

**Key Features:**
- **Payment Processing** - Accept cards, wallets, bank transfers
- **Subscriptions** - Recurring billing and subscription management
- **Checkout** - Pre-built, hosted payment pages
- **Payment Intents** - Advanced payment flow control
- **Webhooks** - Real-time event notifications
- **Stripe Connect** - Marketplace and platform payments

### Core Concepts

**Payment Intent**
- Represents a single payment from start to finish
- Tracks payment lifecycle (requires_payment_method → succeeded)
- Handles 3D Secure (SCA) automatically
- Supports multiple payment methods

**Customer**
- Represents a buyer in your system
- Stores payment methods for future use
- Links to subscriptions and invoices

**Subscription**
- Recurring billing for products/services
- Automatic invoice generation
- Handles failed payments and retries

---

## Setup & Configuration

### Installation

```bash
# Install Stripe SDK
npm install stripe @stripe/stripe-js

# For React/Next.js
npm install @stripe/react-stripe-js
```

### Environment Variables

```bash
# .env.local
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Production
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

> [!CAUTION]
> **NEVER** expose your secret key (`sk_`) on the client-side. Only use publishable keys (`pk_`) in frontend code.

### Server-Side Setup

```typescript
// lib/stripe.ts (Server-side ONLY)
import Stripe from 'stripe'

if (!process.env.STRIPE_SECRET_KEY) {
  throw new Error('STRIPE_SECRET_KEY is not set')
}

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY, {
  apiVersion: '2024-12-18.acacia',
  typescript: true,
})
```

### Client-Side Setup

```typescript
// lib/stripe-client.ts (Client-side)
import { loadStripe } from '@stripe/stripe-js'

export const getStripe = () => {
  return loadStripe(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!)
}
```

---

## Payment Methods

### One-Time Payments with Payment Intents

```typescript
// app/api/create-payment-intent/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { stripe } from '@/lib/stripe'

export async function POST(req: NextRequest) {
  try {
    const { amount, currency = 'usd', customerId } = await req.json()

    const paymentIntent = await stripe.paymentIntents.create({
      amount: amount * 100, // Convert to cents
      currency,
      customer: customerId,
      automatic_payment_methods: {
        enabled: true,
      },
      metadata: {
        orderId: 'order_123',
      },
    })

    return NextResponse.json({
      clientSecret: paymentIntent.client_secret,
    })
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    )
  }
}
```

### Client-Side Payment Form

```typescript
// components/checkout-form.tsx
'use client'

import { useState } from 'react'
import {
  PaymentElement,
  useStripe,
  useElements,
} from '@stripe/react-stripe-js'
import { Button } from '@/components/ui/button'

export function CheckoutForm({ amount }: { amount: number }) {
  const stripe = useStripe()
  const elements = useElements()
  const [isLoading, setIsLoading] = useState(false)
  const [message, setMessage] = useState<string | null>(null)

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()

    if (!stripe || !elements) {
      return
    }

    setIsLoading(true)

    const { error } = await stripe.confirmPayment({
      elements,
      confirmParams: {
        return_url: `${window.location.origin}/payment/success`,
      },
    })

    if (error) {
      setMessage(error.message || 'An unexpected error occurred.')
    }

    setIsLoading(false)
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-6">
      <PaymentElement />
      
      {message && (
        <div className="text-sm text-red-600">{message}</div>
      )}
      
      <Button
        type="submit"
        disabled={!stripe || isLoading}
        className="w-full"
      >
        {isLoading ? 'Processing...' : `Pay $${amount}`}
      </Button>
    </form>
  )
}
```

### Payment Element Wrapper

```typescript
// components/payment-wrapper.tsx
'use client'

import { Elements } from '@stripe/react-stripe-js'
import { getStripe } from '@/lib/stripe-client'
import { CheckoutForm } from './checkout-form'
import { useEffect, useState } from 'react'

export function PaymentWrapper({ amount }: { amount: number }) {
  const [clientSecret, setClientSecret] = useState('')

  useEffect(() => {
    fetch('/api/create-payment-intent', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ amount }),
    })
      .then((res) => res.json())
      .then((data) => setClientSecret(data.clientSecret))
  }, [amount])

  if (!clientSecret) {
    return <div>Loading...</div>
  }

  return (
    <Elements
      stripe={getStripe()}
      options={{
        clientSecret,
        appearance: {
          theme: 'stripe',
          variables: {
            colorPrimary: '#0070f3',
          },
        },
      }}
    >
      <CheckoutForm amount={amount} />
    </Elements>
  )
}
```

---

## Checkout Integration

### Stripe Checkout (Hosted)

```typescript
// app/api/checkout/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { stripe } from '@/lib/stripe'

export async function POST(req: NextRequest) {
  try {
    const { priceId, customerId, mode = 'payment' } = await req.json()

    const session = await stripe.checkout.sessions.create({
      customer: customerId,
      line_items: [
        {
          price: priceId,
          quantity: 1,
        },
      ],
      mode, // 'payment' | 'subscription' | 'setup'
      success_url: `${req.headers.get('origin')}/success?session_id={CHECKOUT_SESSION_ID}`,
      cancel_url: `${req.headers.get('origin')}/cancel`,
      metadata: {
        userId: 'user_123',
      },
    })

    return NextResponse.json({ url: session.url })
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    )
  }
}
```

### Redirect to Checkout

```typescript
// components/checkout-button.tsx
'use client'

import { useState } from 'react'
import { Button } from '@/components/ui/button'

export function CheckoutButton({ priceId }: { priceId: string }) {
  const [isLoading, setIsLoading] = useState(false)

  const handleCheckout = async () => {
    setIsLoading(true)

    try {
      const response = await fetch('/api/checkout', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ priceId, mode: 'subscription' }),
      })

      const { url } = await response.json()
      window.location.href = url
    } catch (error) {
      console.error('Error:', error)
      setIsLoading(false)
    }
  }

  return (
    <Button onClick={handleCheckout} disabled={isLoading}>
      {isLoading ? 'Loading...' : 'Subscribe Now'}
    </Button>
  )
}
```

### Retrieve Checkout Session

```typescript
// app/success/page.tsx
import { stripe } from '@/lib/stripe'
import { redirect } from 'next/navigation'

export default async function SuccessPage({
  searchParams,
}: {
  searchParams: { session_id: string }
}) {
  if (!searchParams.session_id) {
    redirect('/')
  }

  const session = await stripe.checkout.sessions.retrieve(
    searchParams.session_id,
    {
      expand: ['customer', 'subscription'],
    }
  )

  return (
    <div className="container mx-auto py-10">
      <h1 className="text-3xl font-bold">Payment Successful!</h1>
      <p className="mt-4">Thank you for your purchase.</p>
      <pre className="mt-4 bg-gray-100 p-4 rounded">
        {JSON.stringify(session, null, 2)}
      </pre>
    </div>
  )
}
```

---

## Subscriptions & Billing

### Create Subscription

```typescript
// app/api/subscriptions/create/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { stripe } from '@/lib/stripe'

export async function POST(req: NextRequest) {
  try {
    const { customerId, priceId, paymentMethodId } = await req.json()

    // Attach payment method to customer
    await stripe.paymentMethods.attach(paymentMethodId, {
      customer: customerId,
    })

    // Set as default payment method
    await stripe.customers.update(customerId, {
      invoice_settings: {
        default_payment_method: paymentMethodId,
      },
    })

    // Create subscription
    const subscription = await stripe.subscriptions.create({
      customer: customerId,
      items: [{ price: priceId }],
      payment_settings: {
        payment_method_types: ['card'],
        save_default_payment_method: 'on_subscription',
      },
      expand: ['latest_invoice.payment_intent'],
    })

    return NextResponse.json(subscription)
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    )
  }
}
```

### Manage Subscription

```typescript
// app/api/subscriptions/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { stripe } from '@/lib/stripe'

// Update subscription
export async function PATCH(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  try {
    const { priceId } = await req.json()

    const subscription = await stripe.subscriptions.retrieve(params.id)

    const updatedSubscription = await stripe.subscriptions.update(params.id, {
      items: [
        {
          id: subscription.items.data[0].id,
          price: priceId,
        },
      ],
      proration_behavior: 'create_prorations',
    })

    return NextResponse.json(updatedSubscription)
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    )
  }
}

// Cancel subscription
export async function DELETE(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  try {
    const { cancelAtPeriodEnd = true } = await req.json()

    const subscription = await stripe.subscriptions.update(params.id, {
      cancel_at_period_end: cancelAtPeriodEnd,
    })

    return NextResponse.json(subscription)
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    )
  }
}
```

### Customer Portal

```typescript
// app/api/customer-portal/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { stripe } from '@/lib/stripe'

export async function POST(req: NextRequest) {
  try {
    const { customerId } = await req.json()

    const session = await stripe.billingPortal.sessions.create({
      customer: customerId,
      return_url: `${req.headers.get('origin')}/dashboard`,
    })

    return NextResponse.json({ url: session.url })
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    )
  }
}
```

---

## Webhooks

> [!IMPORTANT]
> Webhooks are critical for production. They provide real-time notifications about payment events.

### Webhook Handler

```typescript
// app/api/webhooks/stripe/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { stripe } from '@/lib/stripe'
import Stripe from 'stripe'

export async function POST(req: NextRequest) {
  const body = await req.text()
  const signature = req.headers.get('stripe-signature')!

  let event: Stripe.Event

  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    )
  } catch (error: any) {
    console.error('Webhook signature verification failed:', error.message)
    return NextResponse.json(
      { error: 'Webhook signature verification failed' },
      { status: 400 }
    )
  }

  // Handle the event
  try {
    switch (event.type) {
      case 'checkout.session.completed':
        await handleCheckoutSessionCompleted(event.data.object)
        break

      case 'customer.subscription.created':
        await handleSubscriptionCreated(event.data.object)
        break

      case 'customer.subscription.updated':
        await handleSubscriptionUpdated(event.data.object)
        break

      case 'customer.subscription.deleted':
        await handleSubscriptionDeleted(event.data.object)
        break

      case 'invoice.payment_succeeded':
        await handleInvoicePaymentSucceeded(event.data.object)
        break

      case 'invoice.payment_failed':
        await handleInvoicePaymentFailed(event.data.object)
        break

      case 'payment_intent.succeeded':
        await handlePaymentIntentSucceeded(event.data.object)
        break

      case 'payment_intent.payment_failed':
        await handlePaymentIntentFailed(event.data.object)
        break

      default:
        console.log(`Unhandled event type: ${event.type}`)
    }

    return NextResponse.json({ received: true })
  } catch (error: any) {
    console.error('Webhook handler error:', error)
    return NextResponse.json(
      { error: 'Webhook handler failed' },
      { status: 500 }
    )
  }
}

// Event handlers
async function handleCheckoutSessionCompleted(
  session: Stripe.Checkout.Session
) {
  console.log('Checkout session completed:', session.id)
  
  // Update database with subscription info
  if (session.mode === 'subscription') {
    const subscriptionId = session.subscription as string
    const customerId = session.customer as string
    
    // Save to database
    // await db.subscription.create({
    //   userId: session.metadata?.userId,
    //   stripeSubscriptionId: subscriptionId,
    //   stripeCustomerId: customerId,
    //   status: 'active',
    // })
  }
}

async function handleSubscriptionCreated(
  subscription: Stripe.Subscription
) {
  console.log('Subscription created:', subscription.id)
  // Update user's subscription status in database
}

async function handleSubscriptionUpdated(
  subscription: Stripe.Subscription
) {
  console.log('Subscription updated:', subscription.id)
  // Update subscription in database
}

async function handleSubscriptionDeleted(
  subscription: Stripe.Subscription
) {
  console.log('Subscription deleted:', subscription.id)
  // Mark subscription as canceled in database
}

async function handleInvoicePaymentSucceeded(
  invoice: Stripe.Invoice
) {
  console.log('Invoice payment succeeded:', invoice.id)
  // Send receipt email
}

async function handleInvoicePaymentFailed(
  invoice: Stripe.Invoice
) {
  console.log('Invoice payment failed:', invoice.id)
  // Send payment failure email
  // Update subscription status
}

async function handlePaymentIntentSucceeded(
  paymentIntent: Stripe.PaymentIntent
) {
  console.log('Payment intent succeeded:', paymentIntent.id)
  // Fulfill order
}

async function handlePaymentIntentFailed(
  paymentIntent: Stripe.PaymentIntent
) {
  console.log('Payment intent failed:', paymentIntent.id)
  // Notify user of failure
}
```

### Webhook Configuration

```bash
# Install Stripe CLI for local testing
brew install stripe/stripe-cli/stripe

# Login to Stripe
stripe login

# Forward webhooks to local endpoint
stripe listen --forward-to localhost:3000/api/webhooks/stripe

# Trigger test events
stripe trigger checkout.session.completed
stripe trigger customer.subscription.created
stripe trigger invoice.payment_succeeded
```

---

## Security & Compliance

### PCI DSS Compliance

> [!CAUTION]
> Never store raw card details on your servers. Use Stripe Elements or Checkout to handle sensitive data.

**Compliance Levels:**
- **Stripe Checkout/Elements** - SAQ A (simplest, ~20 questions)
- **Custom Integration** - SAQ A-EP or SAQ D (complex, 300+ questions)

### API Key Security

```typescript
// ✅ GOOD: Server-side only
import { stripe } from '@/lib/stripe' // Uses secret key

// ❌ BAD: Never expose secret key on client
const stripe = new Stripe('sk_live_...') // NEVER do this in client code

// ✅ GOOD: Client-side
const stripe = await loadStripe('pk_live_...') // Publishable key only
```

### Webhook Signature Verification

```typescript
// ALWAYS verify webhook signatures
try {
  event = stripe.webhooks.constructEvent(
    body,
    signature,
    process.env.STRIPE_WEBHOOK_SECRET!
  )
} catch (error) {
  // Invalid signature - reject the request
  return NextResponse.json({ error: 'Invalid signature' }, { status: 400 })
}
```

### 3D Secure (SCA Compliance)

```typescript
// Payment Intents automatically handle 3D Secure
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  automatic_payment_methods: {
    enabled: true,
  },
  // 3D Secure will be triggered automatically when required
})

// Manual 3D Secure request
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  payment_method_options: {
    card: {
      request_three_d_secure: 'any', // 'automatic' | 'any'
    },
  },
})
```

### Idempotency

```typescript
// Prevent duplicate charges with idempotency keys
const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2000,
    currency: 'usd',
  },
  {
    idempotencyKey: `order_${orderId}`,
  }
)
```

---

## Testing

### Test Cards

```typescript
// Test card numbers
const testCards = {
  success: '4242424242424242',
  decline: '4000000000000002',
  insufficientFunds: '4000000000009995',
  require3DS: '4000002500003155',
  require3DSDecline: '4000008400001629',
}
```

### Test Mode

```bash
# Use test keys for development
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...

# Use live keys for production
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
```

### Testing Webhooks Locally

```bash
# Forward webhooks to local server
stripe listen --forward-to localhost:3000/api/webhooks/stripe

# Trigger specific events
stripe trigger checkout.session.completed
stripe trigger customer.subscription.created
stripe trigger invoice.payment_failed
```

---

## Production Deployment

### Environment Variables

```bash
# Vercel
vercel env add STRIPE_SECRET_KEY
vercel env add STRIPE_WEBHOOK_SECRET
vercel env add NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY

# Set for production environment
```

### Webhook Endpoints

```bash
# Production webhook URL
https://yourdomain.com/api/webhooks/stripe

# Configure in Stripe Dashboard:
# 1. Go to Developers > Webhooks
# 2. Add endpoint
# 3. Select events to listen for
# 4. Copy webhook secret to environment variables
```

### Error Handling

```typescript
// Comprehensive error handling
export async function POST(req: NextRequest) {
  try {
    const paymentIntent = await stripe.paymentIntents.create({
      amount: 2000,
      currency: 'usd',
    })

    return NextResponse.json({ clientSecret: paymentIntent.client_secret })
  } catch (error: any) {
    console.error('Stripe error:', error)

    // Handle specific Stripe errors
    if (error.type === 'StripeCardError') {
      return NextResponse.json(
        { error: 'Your card was declined.' },
        { status: 400 }
      )
    }

    if (error.type === 'StripeInvalidRequestError') {
      return NextResponse.json(
        { error: 'Invalid parameters.' },
        { status: 400 }
      )
    }

    if (error.type === 'StripeAPIError') {
      return NextResponse.json(
        { error: 'Internal server error. Please try again.' },
        { status: 500 }
      )
    }

    return NextResponse.json(
      { error: 'An unexpected error occurred.' },
      { status: 500 }
    )
  }
}
```

### Logging & Monitoring

```typescript
// Log important events
console.log('Payment Intent created:', {
  id: paymentIntent.id,
  amount: paymentIntent.amount,
  currency: paymentIntent.currency,
  status: paymentIntent.status,
})

// Monitor webhook processing
console.log('Webhook received:', {
  type: event.type,
  id: event.id,
  created: event.created,
})

// Use monitoring tools
// - Stripe Dashboard (Logs, Events)
// - Sentry for error tracking
// - DataDog/New Relic for APM
```

---

## Production Checklist

### Pre-Deployment

- [ ] **API Keys**
  - [ ] Test keys used in development
  - [ ] Live keys configured for production
  - [ ] Secret keys never exposed on client
  - [ ] API keys rotated before going live

- [ ] **Security**
  - [ ] Webhook signatures verified
  - [ ] HTTPS enabled on all endpoints
  - [ ] PCI DSS compliance level determined
  - [ ] 3D Secure enabled for SCA compliance
  - [ ] Idempotency keys implemented

- [ ] **Webhooks**
  - [ ] Webhook endpoint created in Stripe Dashboard
  - [ ] Webhook secret stored in environment variables
  - [ ] All necessary events selected
  - [ ] Webhook handler tested locally
  - [ ] Duplicate event handling implemented

- [ ] **Testing**
  - [ ] Test cards used for development
  - [ ] Successful payment flow tested
  - [ ] Failed payment flow tested
  - [ ] 3D Secure flow tested
  - [ ] Subscription lifecycle tested
  - [ ] Webhook events tested

- [ ] **Error Handling**
  - [ ] All Stripe errors handled
  - [ ] User-friendly error messages
  - [ ] Logging implemented
  - [ ] Monitoring configured

### Post-Deployment

- [ ] **Monitoring**
  - [ ] Stripe Dashboard monitored
  - [ ] Webhook delivery monitored
  - [ ] Payment success rate tracked
  - [ ] Failed payments investigated

- [ ] **Compliance**
  - [ ] PCI DSS SAQ completed
  - [ ] Privacy policy updated
  - [ ] Terms of service updated
  - [ ] Refund policy defined

- [ ] **Documentation**
  - [ ] API integration documented
  - [ ] Webhook events documented
  - [ ] Error codes documented
  - [ ] Runbook created

---

## Additional Resources

### Official Documentation
- [Stripe Documentation](https://stripe.com/docs)
- [Stripe API Reference](https://stripe.com/docs/api)
- [Stripe CLI](https://stripe.com/docs/stripe-cli)

### Integration Guides
- [Next.js Integration](https://stripe.com/docs/payments/quickstart)
- [React Integration](https://stripe.com/docs/stripe-js/react)
- [Webhooks Guide](https://stripe.com/docs/webhooks)

### Community
- [Stripe Discord](https://discord.gg/stripe)
- [Stripe GitHub](https://github.com/stripe)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/stripe-payments)

---

## Version History

- **v1.0** (January 2026) - Initial production-level skills guide
  - Payment Intents integration
  - Stripe Checkout setup
  - Subscription management
  - Webhook handling
  - Security best practices
  - Production deployment

---

> **Note:** This guide is based on Stripe API version 2024-12-18. Always refer to the [official documentation](https://stripe.com/docs) for the most up-to-date information.
