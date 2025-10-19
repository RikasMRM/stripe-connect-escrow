# Stripe Connect Escrow POC - Complete Implementation Plan

## 📋 Table of Contents
1. [Executive Summary](#executive-summary)
2. [System Architecture](#system-architecture)
3. [Database Schema](#database-schema)
4. [Implementation Phases](#implementation-phases)
5. [Payment Flows](#payment-flows)
6. [Technical Decisions](#technical-decisions)
7. [Security Considerations](#security-considerations)
8. [Cost Analysis](#cost-analysis)
9. [Testing Strategy](#testing-strategy)
10. [Next Steps](#next-steps)

---

## 🎯 Executive Summary

### What We're Building
A **proof-of-concept marketplace payment system** with escrow functionality using Stripe Connect for Prelo - a peer-to-peer marketplace for buying and selling used items.

### Core Features
- ✅ **Escrow Payments**: Buyer pays → Stripe holds funds → Released after delivery confirmation
- ✅ **Seller Onboarding**: KYC/compliance handled automatically by Stripe
- ✅ **In-App Wallet**: Sellers see balance and withdraw on demand
- ✅ **Dispute Resolution**: Support team can issue full/partial refunds
- ✅ **Zero Liability**: Funds never touch Prelo's bank account

### Timeline
**10 days** to complete POC

### Tech Stack
- **Backend**: NestJS + Prisma + PostgreSQL
- **Frontend**: Next.js 14 (App Router) + TypeScript
- **Payments**: Stripe Connect (Express Accounts)
- **API**: RESTful with webhook handlers

---

## 🏗️ System Architecture

### Backend Structure (NestJS)

```
backend/
├── src/
│   ├── modules/
│   │   ├── stripe/
│   │   │   ├── stripe.module.ts
│   │   │   ├── stripe.service.ts                 # Core Stripe operations
│   │   │   ├── stripe-connect.service.ts         # Connect account management
│   │   │   ├── stripe-webhook.controller.ts      # Webhook endpoint
│   │   │   └── dto/
│   │   │       ├── create-payment-intent.dto.ts
│   │   │       ├── create-payout.dto.ts
│   │   │       └── handle-dispute.dto.ts
│   │   │
│   │   ├── payments/
│   │   │   ├── payments.module.ts
│   │   │   ├── payments.service.ts               # Payment logic
│   │   │   ├── payments.controller.ts            # Payment endpoints
│   │   │   ├── entities/
│   │   │   │   ├── payment-transaction.entity.ts
│   │   │   │   ├── escrow-transaction.entity.ts
│   │   │   │   └── payout.entity.ts
│   │   │   └── enums/
│   │   │       ├── payment-status.enum.ts
│   │   │       └── dispute-status.enum.ts
│   │   │
│   │   ├── users/
│   │   │   ├── users.module.ts
│   │   │   ├── users.service.ts                  # User management
│   │   │   ├── users.controller.ts
│   │   │   └── entities/
│   │   │       ├── user.entity.ts
│   │   │       └── stripe-account.entity.ts
│   │   │
│   │   ├── orders/
│   │   │   ├── orders.module.ts
│   │   │   ├── orders.service.ts                 # Order lifecycle
│   │   │   ├── orders.controller.ts
│   │   │   └── entities/
│   │   │       └── order.entity.ts
│   │   │
│   │   └── disputes/
│   │       ├── disputes.module.ts
│   │       ├── disputes.service.ts               # Dispute resolution
│   │       ├── disputes.controller.ts
│   │       └── entities/
│   │           └── dispute.entity.ts
│   │
│   ├── common/
│   │   ├── decorators/
│   │   │   └── stripe-webhook.decorator.ts       # Custom decorators
│   │   ├── guards/
│   │   │   ├── auth.guard.ts                     # Authentication
│   │   │   └── stripe-signature.guard.ts         # Webhook verification
│   │   └── interfaces/
│   │       └── stripe-event.interface.ts
│   │
│   └── config/
│       ├── database.config.ts
│       └── stripe.config.ts
```

### Frontend Structure (Next.js)

```
frontend/
├── src/
│   ├── app/
│   │   ├── (marketplace)/
│   │   │   ├── checkout/
│   │   │   │   └── page.tsx                      # Stripe checkout page
│   │   │   ├── orders/
│   │   │   │   ├── page.tsx                      # Order list
│   │   │   │   └── [orderId]/
│   │   │   │       ├── page.tsx                  # Order details
│   │   │   │       └── confirm-delivery/
│   │   │   │           └── page.tsx              # Delivery confirmation
│   │   │   └── wallet/
│   │   │       ├── page.tsx                      # Wallet dashboard
│   │   │       └── withdraw/
│   │   │           └── page.tsx                  # Withdrawal form
│   │   │
│   │   ├── (seller)/
│   │   │   ├── onboarding/
│   │   │   │   └── page.tsx                      # Stripe Connect onboarding
│   │   │   └── dashboard/
│   │   │       └── page.tsx                      # Seller dashboard
│   │   │
│   │   └── (admin)/
│   │       └── disputes/
│   │           └── [disputeId]/
│   │               └── page.tsx                  # Dispute resolution
│   │
│   ├── components/
│   │   ├── checkout/
│   │   │   ├── CheckoutForm.tsx                  # Stripe Elements form
│   │   │   └── PaymentMethodSelector.tsx
│   │   ├── orders/
│   │   │   ├── OrderCard.tsx
│   │   │   ├── DeliveryConfirmation.tsx
│   │   │   └── DisputeForm.tsx
│   │   ├── wallet/
│   │   │   ├── BalanceCard.tsx                   # Balance display
│   │   │   ├── TransactionHistory.tsx
│   │   │   └── WithdrawForm.tsx
│   │   └── seller/
│   │       ├── OnboardingFlow.tsx
│   │       └── ConnectAccountStatus.tsx
│   │
│   ├── lib/
│   │   ├── stripe/
│   │   │   ├── client.ts                         # Client-side Stripe
│   │   │   ├── server.ts                         # Server-side Stripe
│   │   │   └── hooks.ts                          # React hooks
│   │   └── api/
│   │       ├── payments.ts                       # Payment API calls
│   │       ├── orders.ts
│   │       └── disputes.ts
│   │
│   └── types/
│       ├── payment.types.ts
│       ├── order.types.ts
│       └── dispute.types.ts
```

---

## 💾 Database Schema

### Entity Relationship Diagram

```
User (1) ----< (M) Order (M) >---- (1) User
  |                  |
  |                  |
  v                  v
StripeAccount    PaymentTransaction
                     |
                     v
                EscrowTransaction

User (Seller) (1) ----< (M) SellerBalance
                                |
                                v
                            Payout

Order (1) ----< (M) Dispute
```

### Database Entities

#### 1. User Entity
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR(255) UNIQUE NOT NULL,
  role VARCHAR(20) NOT NULL CHECK (role IN ('buyer', 'seller', 'both')),
  stripe_customer_id VARCHAR(255),              -- For buyers (card storage)
  stripe_connect_account_id VARCHAR(255),       -- For sellers (payouts)
  stripe_account_status VARCHAR(20),            -- 'pending', 'active', 'restricted'
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_stripe_customer ON users(stripe_customer_id);
CREATE INDEX idx_users_stripe_connect ON users(stripe_connect_account_id);
```

#### 2. Order Entity
```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  buyer_id UUID NOT NULL REFERENCES users(id),
  seller_id UUID NOT NULL REFERENCES users(id),
  product_id UUID NOT NULL,
  product_name VARCHAR(255) NOT NULL,
  amount BIGINT NOT NULL,                       -- In cents (e.g., 5000 = $50.00)
  shipping_cost BIGINT NOT NULL,
  total_amount BIGINT NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'pending',
  -- Status: 'pending', 'paid', 'shipped', 'delivered', 'completed', 'disputed', 'refunded'
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  paid_at TIMESTAMP,
  shipped_at TIMESTAMP,
  delivered_at TIMESTAMP,
  completed_at TIMESTAMP,

  CONSTRAINT check_buyer_seller CHECK (buyer_id != seller_id)
);

CREATE INDEX idx_orders_buyer ON orders(buyer_id);
CREATE INDEX idx_orders_seller ON orders(seller_id);
CREATE INDEX idx_orders_status ON orders(status);
```

#### 3. Payment Transaction Entity
```sql
CREATE TABLE payment_transactions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  order_id UUID NOT NULL REFERENCES orders(id),
  stripe_payment_intent_id VARCHAR(255) UNIQUE NOT NULL,
  stripe_charge_id VARCHAR(255),
  stripe_transfer_id VARCHAR(255),              -- Set when funds released

  amount BIGINT NOT NULL,                       -- Total charge amount
  platform_fee BIGINT NOT NULL,                 -- Platform's fee
  seller_amount BIGINT NOT NULL,                -- Amount seller receives
  refund_amount BIGINT DEFAULT 0,               -- Amount refunded (if any)

  status VARCHAR(30) NOT NULL DEFAULT 'pending',
  -- Status: 'pending', 'held', 'released', 'refunded', 'partially_refunded'

  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  held_at TIMESTAMP,
  released_at TIMESTAMP,
  refunded_at TIMESTAMP,

  metadata JSONB                                -- Additional Stripe metadata
);

CREATE INDEX idx_payment_stripe_pi ON payment_transactions(stripe_payment_intent_id);
CREATE INDEX idx_payment_order ON payment_transactions(order_id);
CREATE INDEX idx_payment_status ON payment_transactions(status);
```

#### 4. Escrow Transaction Entity
```sql
CREATE TABLE escrow_transactions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  payment_transaction_id UUID NOT NULL REFERENCES payment_transactions(id),

  status VARCHAR(20) NOT NULL DEFAULT 'held',
  -- Status: 'held', 'released', 'refunded', 'partially_refunded'

  held_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  released_at TIMESTAMP,
  refunded_at TIMESTAMP,

  notes TEXT                                    -- Internal notes
);

CREATE INDEX idx_escrow_payment ON escrow_transactions(payment_transaction_id);
CREATE INDEX idx_escrow_status ON escrow_transactions(status);
```

#### 5. Seller Balance Entity
```sql
CREATE TABLE seller_balances (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  seller_id UUID NOT NULL REFERENCES users(id) UNIQUE,

  available_balance BIGINT NOT NULL DEFAULT 0,  -- Can withdraw immediately
  pending_balance BIGINT NOT NULL DEFAULT 0,    -- In escrow
  lifetime_earnings BIGINT NOT NULL DEFAULT 0,  -- Total ever earned

  last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_seller_balance_seller ON seller_balances(seller_id);
```

#### 6. Payout Entity
```sql
CREATE TABLE payouts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  seller_id UUID NOT NULL REFERENCES users(id),
  stripe_payout_id VARCHAR(255) UNIQUE NOT NULL,

  amount BIGINT NOT NULL,                       -- Amount withdrawn
  status VARCHAR(20) NOT NULL DEFAULT 'pending',
  -- Status: 'pending', 'in_transit', 'paid', 'failed', 'canceled'

  failure_reason TEXT,                          -- If failed

  initiated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expected_arrival_date TIMESTAMP,
  completed_at TIMESTAMP
);

CREATE INDEX idx_payout_seller ON payouts(seller_id);
CREATE INDEX idx_payout_stripe ON payouts(stripe_payout_id);
CREATE INDEX idx_payout_status ON payouts(status);
```

#### 7. Dispute Entity
```sql
CREATE TABLE disputes (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  order_id UUID NOT NULL REFERENCES orders(id),
  payment_transaction_id UUID NOT NULL REFERENCES payment_transactions(id),

  raised_by VARCHAR(10) NOT NULL CHECK (raised_by IN ('buyer', 'seller')),
  raised_by_user_id UUID NOT NULL REFERENCES users(id),

  reason TEXT NOT NULL,
  evidence_urls TEXT[],                         -- Array of evidence image URLs

  status VARCHAR(20) NOT NULL DEFAULT 'open',
  -- Status: 'open', 'under_review', 'resolved', 'closed'

  resolution VARCHAR(20),
  -- Resolution: 'full_refund', 'partial_refund', 'no_refund'

  refund_amount BIGINT,                         -- If partial refund

  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  reviewed_at TIMESTAMP,
  resolved_at TIMESTAMP,
  resolved_by UUID REFERENCES users(id),        -- Admin who resolved
  resolution_notes TEXT                         -- Admin's notes
);

CREATE INDEX idx_dispute_order ON disputes(order_id);
CREATE INDEX idx_dispute_status ON disputes(status);
CREATE INDEX idx_dispute_raised_by ON disputes(raised_by_user_id);
```

---

## 📅 Implementation Phases

### **Phase 1: Setup & Architecture** (Day 1-2)

#### Day 1: Project Setup
- [ ] Initialize NestJS backend with Prisma
- [ ] Initialize Next.js 14 frontend with App Router
- [ ] Set up PostgreSQL database
- [ ] Install dependencies:
  ```bash
  # Backend
  npm install @nestjs/common @nestjs/core stripe @prisma/client
  npm install -D prisma

  # Frontend
  npm install @stripe/stripe-js @stripe/react-stripe-js
  ```
- [ ] Configure environment variables:
  ```env
  # Backend .env
  DATABASE_URL=postgresql://user:pass@localhost:5432/stripe_poc
  STRIPE_SECRET_KEY=sk_test_...
  STRIPE_WEBHOOK_SECRET=whsec_...
  FRONTEND_URL=http://localhost:3000

  # Frontend .env
  NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
  NEXT_PUBLIC_API_URL=http://localhost:3001
  ```

#### Day 2: Database & Core Modules
- [ ] Create all database entities
- [ ] Run migrations
- [ ] Set up base modules (Users, Orders, Payments, Stripe)
- [ ] Create DTOs and interfaces
- [ ] Set up authentication middleware

---

### **Phase 2: Database Design** (Day 1)
*(Runs parallel with Phase 1)*

- [ ] Design all entities (see Database Schema section)
- [ ] Create Prisma schema and migrations
- [ ] Seed test data for development
- [ ] Set up database indexes for performance

---

### **Phase 3: Stripe Connect Integration** (Day 2-4)

#### Day 2-3: Seller Onboarding

**Backend Implementation:**

```typescript
// stripe-connect.service.ts

@Injectable()
export class StripeConnectService {
  constructor(
    @InjectRepository(User) private userRepo: Repository<User>,
    private stripeService: StripeService,
  ) {}

  /**
   * Create Stripe Connect Express account for seller
   */
  async createConnectAccount(userId: string) {
    const user = await this.userRepo.findOne({ where: { id: userId } });

    if (user.stripe_connect_account_id) {
      throw new Error('User already has a Connect account');
    }

    // Create Stripe Connect account
    const account = await this.stripeService.stripe.accounts.create({
      type: 'express',
      country: 'AU', // Australia only
      email: user.email,
      capabilities: {
        card_payments: { requested: true },
        transfers: { requested: true },
      },
      business_type: 'individual',
    });

    // Save account ID
    user.stripe_connect_account_id = account.id;
    user.stripe_account_status = 'pending';
    await this.userRepo.save(user);

    // Generate onboarding link
    const accountLink = await this.stripeService.stripe.accountLinks.create({
      account: account.id,
      refresh_url: `${process.env.FRONTEND_URL}/seller/onboarding?refresh=true`,
      return_url: `${process.env.FRONTEND_URL}/seller/dashboard`,
      type: 'account_onboarding',
    });

    return {
      accountId: account.id,
      onboardingUrl: accountLink.url,
    };
  }

  /**
   * Get account onboarding/dashboard link
   */
  async getAccountLink(userId: string, type: 'onboarding' | 'dashboard' = 'dashboard') {
    const user = await this.userRepo.findOne({ where: { id: userId } });

    if (!user.stripe_connect_account_id) {
      throw new Error('User does not have a Connect account');
    }

    if (type === 'dashboard') {
      const loginLink = await this.stripeService.stripe.accounts.createLoginLink(
        user.stripe_connect_account_id
      );
      return { url: loginLink.url };
    }

    const accountLink = await this.stripeService.stripe.accountLinks.create({
      account: user.stripe_connect_account_id,
      refresh_url: `${process.env.FRONTEND_URL}/seller/onboarding?refresh=true`,
      return_url: `${process.env.FRONTEND_URL}/seller/dashboard`,
      type: 'account_onboarding',
    });

    return { url: accountLink.url };
  }

  /**
   * Check if seller can accept payments
   */
  async getAccountStatus(userId: string) {
    const user = await this.userRepo.findOne({ where: { id: userId } });

    if (!user.stripe_connect_account_id) {
      return { canAcceptPayments: false, status: 'not_created' };
    }

    const account = await this.stripeService.stripe.accounts.retrieve(
      user.stripe_connect_account_id
    );

    const canAcceptPayments = account.charges_enabled && account.payouts_enabled;

    // Update local status
    user.stripe_account_status = canAcceptPayments ? 'active' : 'pending';
    await this.userRepo.save(user);

    return {
      canAcceptPayments,
      status: user.stripe_account_status,
      requirementsNeeded: account.requirements?.currently_due || [],
    };
  }
}
```

**Frontend Component:**

```typescript
// app/(seller)/onboarding/page.tsx

'use client';

import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';

export default function SellerOnboardingPage() {
  const [loading, setLoading] = useState(false);
  const [onboardingUrl, setOnboardingUrl] = useState<string | null>(null);
  const router = useRouter();

  const startOnboarding = async () => {
    setLoading(true);

    try {
      const response = await fetch('/api/seller/connect-account', {
        method: 'POST',
      });

      const data = await response.json();

      // Redirect to Stripe onboarding
      window.location.href = data.onboardingUrl;
    } catch (error) {
      console.error('Failed to start onboarding:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-2xl mx-auto p-8">
      <h1 className="text-3xl font-bold mb-4">Become a Seller</h1>
      <p className="text-gray-600 mb-6">
        To sell on Prelo, you'll need to verify your identity with Stripe.
        This helps keep the marketplace safe and secure.
      </p>

      <div className="bg-blue-50 p-6 rounded-lg mb-6">
        <h3 className="font-semibold mb-2">What you'll need:</h3>
        <ul className="list-disc list-inside space-y-1 text-sm">
          <li>Government-issued ID</li>
          <li>Bank account details</li>
          <li>Business information (if applicable)</li>
          <li>5-10 minutes to complete</li>
        </ul>
      </div>

      <button
        onClick={startOnboarding}
        disabled={loading}
        className="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 disabled:bg-gray-400"
      >
        {loading ? 'Loading...' : 'Start Verification'}
      </button>
    </div>
  );
}
```

#### Day 3-4: Payment Intent Creation (Checkout)

**Backend Service:**

```typescript
// payments.service.ts

@Injectable()
export class PaymentsService {
  constructor(
    @InjectRepository(Order) private orderRepo: Repository<Order>,
    @InjectRepository(PaymentTransaction) private paymentRepo: Repository<PaymentTransaction>,
    @InjectRepository(EscrowTransaction) private escrowRepo: Repository<EscrowTransaction>,
    @InjectRepository(User) private userRepo: Repository<User>,
    private stripeService: StripeService,
  ) {}

  /**
   * Create payment intent for order (buyer initiates payment)
   */
  async createPaymentIntent(orderId: string, buyerId: string) {
    const order = await this.orderRepo.findOne({
      where: { id: orderId },
      relations: ['buyer', 'seller'],
    });

    if (!order) throw new NotFoundException('Order not found');
    if (order.buyer_id !== buyerId) throw new ForbiddenException('Not your order');
    if (order.status !== 'pending') throw new BadRequestException('Order already paid');

    const seller = await this.userRepo.findOne({ where: { id: order.seller_id } });

    if (!seller.stripe_connect_account_id) {
      throw new BadRequestException('Seller has not completed onboarding');
    }

    // Calculate fees
    const platformFeePercent = 0.05; // 5%
    const platformFeeFixed = 50; // $0.50
    const platformFee = Math.round(order.amount * platformFeePercent) + platformFeeFixed;
    const sellerAmount = order.amount - platformFee;

    // Create PaymentIntent with destination charges
    const paymentIntent = await this.stripeService.stripe.paymentIntents.create({
      amount: order.total_amount, // Product + shipping
      currency: 'aud',
      customer: order.buyer.stripe_customer_id,

      // Key settings for escrow
      capture_method: 'automatic', // Charge immediately

      // Platform fee (our commission)
      application_fee_amount: platformFee,

      // Seller's Connect account (but don't transfer yet!)
      on_behalf_of: seller.stripe_connect_account_id,

      metadata: {
        order_id: order.id,
        buyer_id: order.buyer_id,
        seller_id: order.seller_id,
      },
    });

    // Save payment transaction
    const paymentTransaction = this.paymentRepo.create({
      order_id: order.id,
      stripe_payment_intent_id: paymentIntent.id,
      amount: order.total_amount,
      platform_fee: platformFee,
      seller_amount: sellerAmount,
      status: 'pending',
    });
    await this.paymentRepo.save(paymentTransaction);

    return {
      clientSecret: paymentIntent.client_secret,
      paymentIntentId: paymentIntent.id,
    };
  }

  /**
   * Handle successful payment (called by webhook)
   */
  async handlePaymentSuccess(paymentIntentId: string) {
    const paymentTransaction = await this.paymentRepo.findOne({
      where: { stripe_payment_intent_id: paymentIntentId },
      relations: ['order'],
    });

    if (!paymentTransaction) {
      throw new NotFoundException('Payment transaction not found');
    }

    // Update payment transaction
    paymentTransaction.status = 'held';
    paymentTransaction.held_at = new Date();
    await this.paymentRepo.save(paymentTransaction);

    // Create escrow record
    const escrowTransaction = this.escrowRepo.create({
      payment_transaction_id: paymentTransaction.id,
      status: 'held',
      held_at: new Date(),
    });
    await this.escrowRepo.save(escrowTransaction);

    // Update order status
    const order = paymentTransaction.order;
    order.status = 'paid';
    order.paid_at = new Date();
    await this.orderRepo.save(order);

    // TODO: Send notification to seller
    console.log(`✅ Order ${order.id} paid - Funds held in escrow`);

    return { success: true };
  }
}
```

**Frontend Checkout Form:**

```typescript
// components/checkout/CheckoutForm.tsx

'use client';

import { useState } from 'react';
import { PaymentElement, useStripe, useElements } from '@stripe/react-stripe-js';
import { useRouter } from 'next/navigation';

export default function CheckoutForm({ orderId }: { orderId: string }) {
  const stripe = useStripe();
  const elements = useElements();
  const router = useRouter();
  const [loading, setLoading] = useState(false);
  const [errorMessage, setErrorMessage] = useState<string | null>(null);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();

    if (!stripe || !elements) return;

    setLoading(true);
    setErrorMessage(null);

    try {
      const { error } = await stripe.confirmPayment({
        elements,
        confirmParams: {
          return_url: `${window.location.origin}/orders/${orderId}/confirmation`,
        },
      });

      if (error) {
        setErrorMessage(error.message || 'An error occurred');
      }
    } catch (err) {
      setErrorMessage('Payment failed. Please try again.');
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-6">
      <PaymentElement />

      {errorMessage && (
        <div className="text-red-600 text-sm">{errorMessage}</div>
      )}

      <button
        type="submit"
        disabled={!stripe || loading}
        className="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 disabled:bg-gray-400"
      >
        {loading ? 'Processing...' : 'Pay Now'}
      </button>

      <p className="text-xs text-gray-500 text-center">
        Your payment is secured by Stripe. Funds will be held until you confirm delivery.
      </p>
    </form>
  );
}
```

---

### **Phase 4: Escrow Release & Dispute Handling** (Day 4-6)

#### Day 4-5: Delivery Confirmation & Fund Release

**Backend Service:**

```typescript
// payments.service.ts (continued)

/**
 * Release funds to seller after buyer confirms delivery
 */
async confirmDeliveryAndReleaseFunds(orderId: string, buyerId: string) {
  const order = await this.orderRepo.findOne({
    where: { id: orderId },
    relations: ['buyer', 'seller', 'payment_transaction'],
  });

  if (!order) throw new NotFoundException('Order not found');
  if (order.buyer_id !== buyerId) throw new ForbiddenException('Not your order');
  if (order.status !== 'shipped') {
    throw new BadRequestException('Order must be shipped first');
  }

  const paymentTransaction = order.payment_transaction;

  if (paymentTransaction.status !== 'held') {
    throw new BadRequestException('Funds already released or refunded');
  }

  const seller = await this.userRepo.findOne({ where: { id: order.seller_id } });

  // Create Stripe Transfer to release funds to seller
  const transfer = await this.stripeService.stripe.transfers.create({
    amount: paymentTransaction.seller_amount,
    currency: 'aud',
    destination: seller.stripe_connect_account_id,
    transfer_group: `order_${order.id}`,
    metadata: {
      order_id: order.id,
      payment_transaction_id: paymentTransaction.id,
    },
  });

  // Update payment transaction
  paymentTransaction.stripe_transfer_id = transfer.id;
  paymentTransaction.status = 'released';
  paymentTransaction.released_at = new Date();
  await this.paymentRepo.save(paymentTransaction);

  // Update escrow transaction
  const escrowTransaction = await this.escrowRepo.findOne({
    where: { payment_transaction_id: paymentTransaction.id },
  });
  escrowTransaction.status = 'released';
  escrowTransaction.released_at = new Date();
  await this.escrowRepo.save(escrowTransaction);

  // Update order
  order.status = 'completed';
  order.completed_at = new Date();
  await this.orderRepo.save(order);

  // Update seller balance
  await this.updateSellerBalance(seller.id, paymentTransaction.seller_amount, 'add');

  // TODO: Send notifications
  console.log(`✅ Order ${order.id} completed - Funds released to seller`);

  return { success: true, transferId: transfer.id };
}

/**
 * Update seller's available balance
 */
private async updateSellerBalance(sellerId: string, amount: number, operation: 'add' | 'subtract') {
  let balance = await this.sellerBalanceRepo.findOne({ where: { seller_id: sellerId } });

  if (!balance) {
    balance = this.sellerBalanceRepo.create({
      seller_id: sellerId,
      available_balance: 0,
      pending_balance: 0,
      lifetime_earnings: 0,
    });
  }

  if (operation === 'add') {
    balance.available_balance += amount;
    balance.lifetime_earnings += amount;
  } else {
    balance.available_balance -= amount;
  }

  balance.last_updated = new Date();
  await this.sellerBalanceRepo.save(balance);
}
```

**Frontend Component:**

```typescript
// app/(marketplace)/orders/[orderId]/confirm-delivery/page.tsx

'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';

export default function ConfirmDeliveryPage({ params }: { params: { orderId: string } }) {
  const [loading, setLoading] = useState(false);
  const [showDispute, setShowDispute] = useState(false);
  const router = useRouter();

  const handleConfirmDelivery = async () => {
    if (!confirm('Are you sure you received the item in good condition?')) return;

    setLoading(true);

    try {
      await fetch(`/api/orders/${params.orderId}/confirm-delivery`, {
        method: 'POST',
      });

      alert('✅ Delivery confirmed! Funds released to seller.');
      router.push(`/orders/${params.orderId}/review`);
    } catch (error) {
      alert('Failed to confirm delivery');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-2xl mx-auto p-8">
      <h1 className="text-2xl font-bold mb-6">Confirm Delivery</h1>

      <div className="bg-white shadow rounded-lg p-6 mb-6">
        <h2 className="font-semibold mb-4">Order Details</h2>
        {/* Order details here */}
      </div>

      <div className="space-y-4">
        <button
          onClick={handleConfirmDelivery}
          disabled={loading}
          className="w-full bg-green-600 text-white py-3 rounded-lg hover:bg-green-700"
        >
          ✓ Confirm I Received the Item
        </button>

        <button
          onClick={() => setShowDispute(true)}
          className="w-full bg-red-600 text-white py-3 rounded-lg hover:bg-red-700"
        >
          ⚠ Report an Issue
        </button>
      </div>

      {showDispute && (
        <div className="mt-6 p-4 border border-red-300 rounded-lg">
          <h3 className="font-semibold mb-2">What went wrong?</h3>
          {/* Dispute form component */}
        </div>
      )}
    </div>
  );
}
```

#### Day 5-6: Dispute Resolution System

**Backend Service:**

```typescript
// disputes.service.ts

@Injectable()
export class DisputesService {
  constructor(
    @InjectRepository(Dispute) private disputeRepo: Repository<Dispute>,
    @InjectRepository(Order) private orderRepo: Repository<Order>,
    @InjectRepository(PaymentTransaction) private paymentRepo: Repository<PaymentTransaction>,
    private paymentsService: PaymentsService,
    private stripeService: StripeService,
  ) {}

  /**
   * Create a dispute (buyer or seller)
   */
  async createDispute(
    orderId: string,
    userId: string,
    raisedBy: 'buyer' | 'seller',
    reason: string,
    evidenceUrls: string[] = [],
  ) {
    const order = await this.orderRepo.findOne({
      where: { id: orderId },
      relations: ['payment_transaction'],
    });

    if (!order) throw new NotFoundException('Order not found');

    // Verify user is part of this order
    if (raisedBy === 'buyer' && order.buyer_id !== userId) {
      throw new ForbiddenException('Not your order');
    }
    if (raisedBy === 'seller' && order.seller_id !== userId) {
      throw new ForbiddenException('Not your order');
    }

    // Check if payment is still in escrow
    const paymentTransaction = order.payment_transaction;
    if (paymentTransaction.status !== 'held') {
      throw new BadRequestException('Cannot dispute - funds already released or refunded');
    }

    // Create dispute
    const dispute = this.disputeRepo.create({
      order_id: orderId,
      payment_transaction_id: paymentTransaction.id,
      raised_by: raisedBy,
      raised_by_user_id: userId,
      reason,
      evidence_urls: evidenceUrls,
      status: 'open',
    });
    await this.disputeRepo.save(dispute);

    // Update order status
    order.status = 'disputed';
    await this.orderRepo.save(order);

    // TODO: Notify admin, buyer, and seller
    console.log(`⚠ Dispute created for order ${orderId}`);

    return dispute;
  }

  /**
   * Resolve dispute (admin only)
   */
  async resolveDispute(
    disputeId: string,
    adminId: string,
    resolution: 'full_refund' | 'partial_refund' | 'no_refund',
    refundAmount?: number,
    resolutionNotes?: string,
  ) {
    const dispute = await this.disputeRepo.findOne({
      where: { id: disputeId },
      relations: ['order', 'payment_transaction'],
    });

    if (!dispute) throw new NotFoundException('Dispute not found');
    if (dispute.status === 'resolved') {
      throw new BadRequestException('Dispute already resolved');
    }

    const paymentTransaction = dispute.payment_transaction;
    const order = dispute.order;

    switch (resolution) {
      case 'full_refund':
        await this.processFullRefund(paymentTransaction, order);
        break;

      case 'partial_refund':
        if (!refundAmount || refundAmount <= 0) {
          throw new BadRequestException('Refund amount required for partial refund');
        }
        await this.processPartialRefund(paymentTransaction, order, refundAmount);
        break;

      case 'no_refund':
        await this.processNoRefund(paymentTransaction, order);
        break;
    }

    // Update dispute
    dispute.status = 'resolved';
    dispute.resolution = resolution;
    dispute.refund_amount = refundAmount;
    dispute.resolved_at = new Date();
    dispute.resolved_by = adminId;
    dispute.resolution_notes = resolutionNotes;
    await this.disputeRepo.save(dispute);

    // TODO: Notify buyer and seller
    console.log(`✅ Dispute ${disputeId} resolved: ${resolution}`);

    return dispute;
  }

  /**
   * Process full refund to buyer
   */
  private async processFullRefund(paymentTransaction: PaymentTransaction, order: Order) {
    // Create Stripe refund
    const refund = await this.stripeService.stripe.refunds.create({
      payment_intent: paymentTransaction.stripe_payment_intent_id,
      reason: 'requested_by_customer',
      metadata: {
        order_id: order.id,
        dispute_resolution: 'full_refund',
      },
    });

    // Update payment transaction
    paymentTransaction.status = 'refunded';
    paymentTransaction.refund_amount = paymentTransaction.amount;
    paymentTransaction.refunded_at = new Date();
    await this.paymentRepo.save(paymentTransaction);

    // Update escrow transaction
    const escrowTransaction = await this.escrowRepo.findOne({
      where: { payment_transaction_id: paymentTransaction.id },
    });
    escrowTransaction.status = 'refunded';
    escrowTransaction.refunded_at = new Date();
    await this.escrowRepo.save(escrowTransaction);

    // Update order
    order.status = 'refunded';
    await this.orderRepo.save(order);

    console.log(`💰 Full refund processed: ${refund.id}`);
  }

  /**
   * Process partial refund (buyer gets some, seller gets rest)
   */
  private async processPartialRefund(
    paymentTransaction: PaymentTransaction,
    order: Order,
    refundAmount: number,
  ) {
    // Validate refund amount
    if (refundAmount >= paymentTransaction.seller_amount) {
      throw new BadRequestException('Partial refund amount too high');
    }

    // Create Stripe refund for buyer
    const refund = await this.stripeService.stripe.refunds.create({
      payment_intent: paymentTransaction.stripe_payment_intent_id,
      amount: refundAmount,
      reason: 'requested_by_customer',
      metadata: {
        order_id: order.id,
        dispute_resolution: 'partial_refund',
      },
    });

    // Transfer remaining amount to seller
    const sellerReceives = paymentTransaction.seller_amount - refundAmount;

    const seller = await this.userRepo.findOne({ where: { id: order.seller_id } });

    const transfer = await this.stripeService.stripe.transfers.create({
      amount: sellerReceives,
      currency: 'aud',
      destination: seller.stripe_connect_account_id,
      metadata: {
        order_id: order.id,
        dispute_resolution: 'partial_refund',
      },
    });

    // Update payment transaction
    paymentTransaction.stripe_transfer_id = transfer.id;
    paymentTransaction.status = 'partially_refunded';
    paymentTransaction.refund_amount = refundAmount;
    paymentTransaction.released_at = new Date();
    paymentTransaction.refunded_at = new Date();
    await this.paymentRepo.save(paymentTransaction);

    // Update escrow transaction
    const escrowTransaction = await this.escrowRepo.findOne({
      where: { payment_transaction_id: paymentTransaction.id },
    });
    escrowTransaction.status = 'partially_refunded';
    escrowTransaction.released_at = new Date();
    escrowTransaction.refunded_at = new Date();
    await this.escrowRepo.save(escrowTransaction);

    // Update order
    order.status = 'completed';
    order.completed_at = new Date();
    await this.orderRepo.save(order);

    // Update seller balance
    await this.paymentsService.updateSellerBalance(seller.id, sellerReceives, 'add');

    console.log(`💰 Partial refund: Buyer gets $${refundAmount/100}, Seller gets $${sellerReceives/100}`);
  }

  /**
   * No refund - release full amount to seller
   */
  private async processNoRefund(paymentTransaction: PaymentTransaction, order: Order) {
    // Just release funds to seller (same as confirm delivery)
    await this.paymentsService.confirmDeliveryAndReleaseFunds(order.id, order.buyer_id);

    console.log(`✅ No refund - Full amount released to seller`);
  }
}
```

---

### **Phase 5: Wallet & Withdrawals** (Day 6-7)

#### Day 6: Seller Balance Dashboard

**Backend Service:**

```typescript
// payments.service.ts (continued)

/**
 * Get seller's balance
 */
async getSellerBalance(sellerId: string) {
  let balance = await this.sellerBalanceRepo.findOne({
    where: { seller_id: sellerId },
  });

  if (!balance) {
    // Create initial balance record
    balance = this.sellerBalanceRepo.create({
      seller_id: sellerId,
      available_balance: 0,
      pending_balance: 0,
      lifetime_earnings: 0,
    });
    await this.sellerBalanceRepo.save(balance);
  }

  // Calculate pending balance from held transactions
  const pendingTransactions = await this.paymentRepo.find({
    where: {
      order: { seller_id: sellerId },
      status: 'held',
    },
  });

  const pendingBalance = pendingTransactions.reduce(
    (sum, tx) => sum + tx.seller_amount,
    0
  );

  // Update pending balance
  balance.pending_balance = pendingBalance;
  await this.sellerBalanceRepo.save(balance);

  return {
    available: balance.available_balance,
    pending: balance.pending_balance,
    lifetime: balance.lifetime_earnings,
  };
}

/**
 * Get transaction history
 */
async getTransactionHistory(sellerId: string, limit = 50) {
  const transactions = await this.paymentRepo.find({
    where: {
      order: { seller_id: sellerId },
      status: In(['released', 'refunded', 'partially_refunded']),
    },
    relations: ['order'],
    order: { released_at: 'DESC' },
    take: limit,
  });

  return transactions.map(tx => ({
    id: tx.id,
    orderId: tx.order_id,
    amount: tx.seller_amount,
    status: tx.status,
    date: tx.released_at,
    type: tx.status === 'released' ? 'sale' : 'refund',
  }));
}
```

**Frontend Component:**

```typescript
// app/(marketplace)/wallet/page.tsx

'use client';

import { useEffect, useState } from 'react';
import Link from 'next/link';

interface Balance {
  available: number;
  pending: number;
  lifetime: number;
}

export default function WalletPage() {
  const [balance, setBalance] = useState<Balance | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchBalance();
  }, []);

  const fetchBalance = async () => {
    try {
      const response = await fetch('/api/wallet/balance');
      const data = await response.json();
      setBalance(data);
    } catch (error) {
      console.error('Failed to fetch balance');
    } finally {
      setLoading(false);
    }
  };

  if (loading) return <div>Loading...</div>;

  return (
    <div className="max-w-4xl mx-auto p-8">
      <h1 className="text-3xl font-bold mb-6">My Wallet</h1>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
        {/* Available Balance */}
        <div className="bg-green-50 p-6 rounded-lg">
          <p className="text-sm text-gray-600 mb-1">Available Balance</p>
          <p className="text-3xl font-bold text-green-700">
            ${(balance.available / 100).toFixed(2)}
          </p>
          <p className="text-xs text-gray-500 mt-2">Ready to withdraw</p>
        </div>

        {/* Pending Balance */}
        <div className="bg-yellow-50 p-6 rounded-lg">
          <p className="text-sm text-gray-600 mb-1">Pending Balance</p>
          <p className="text-3xl font-bold text-yellow-700">
            ${(balance.pending / 100).toFixed(2)}
          </p>
          <p className="text-xs text-gray-500 mt-2">In escrow</p>
        </div>

        {/* Lifetime Earnings */}
        <div className="bg-blue-50 p-6 rounded-lg">
          <p className="text-sm text-gray-600 mb-1">Lifetime Earnings</p>
          <p className="text-3xl font-bold text-blue-700">
            ${(balance.lifetime / 100).toFixed(2)}
          </p>
          <p className="text-xs text-gray-500 mt-2">Total earned</p>
        </div>
      </div>

      {/* Withdraw Button */}
      <div className="mb-8">
        <Link
          href="/wallet/withdraw"
          className="inline-block bg-blue-600 text-white px-6 py-3 rounded-lg hover:bg-blue-700"
        >
          Withdraw Funds
        </Link>
      </div>

      {/* Transaction History */}
      <div className="bg-white shadow rounded-lg p-6">
        <h2 className="text-xl font-semibold mb-4">Recent Transactions</h2>
        {/* Transaction list component */}
      </div>
    </div>
  );
}
```

#### Day 7: Withdrawal (Payout) System

**Backend Service:**

```typescript
// payments.service.ts (continued)

/**
 * Create payout (seller withdraws funds)
 */
async createPayout(sellerId: string, amount: number) {
  const balance = await this.getSellerBalance(sellerId);

  // Validate amount
  if (amount <= 0) {
    throw new BadRequestException('Invalid amount');
  }
  if (amount > balance.available) {
    throw new BadRequestException('Insufficient balance');
  }

  const seller = await this.userRepo.findOne({ where: { id: sellerId } });

  if (!seller.stripe_connect_account_id) {
    throw new BadRequestException('Stripe account not connected');
  }

  // Check if seller can receive payouts
  const account = await this.stripeService.stripe.accounts.retrieve(
    seller.stripe_connect_account_id
  );

  if (!account.payouts_enabled) {
    throw new BadRequestException('Payouts not enabled for your account');
  }

  // Create Stripe payout
  const payout = await this.stripeService.stripe.payouts.create(
    {
      amount,
      currency: 'aud',
      method: 'standard', // 1-3 business days
      metadata: {
        seller_id: sellerId,
      },
    },
    {
      stripeAccount: seller.stripe_connect_account_id, // Create on Connect account
    }
  );

  // Save payout record
  const payoutRecord = this.payoutRepo.create({
    seller_id: sellerId,
    stripe_payout_id: payout.id,
    amount,
    status: 'pending',
    expected_arrival_date: new Date(payout.arrival_date * 1000),
  });
  await this.payoutRepo.save(payoutRecord);

  // Deduct from available balance immediately
  await this.updateSellerBalance(sellerId, amount, 'subtract');

  console.log(`💸 Payout created: ${payout.id} for $${amount/100}`);

  return {
    payoutId: payout.id,
    amount,
    expectedArrival: payoutRecord.expected_arrival_date,
  };
}

/**
 * Handle payout webhook events
 */
async handlePayoutPaid(payoutId: string) {
  const payout = await this.payoutRepo.findOne({
    where: { stripe_payout_id: payoutId },
  });

  if (!payout) {
    console.error(`Payout ${payoutId} not found in database`);
    return;
  }

  payout.status = 'paid';
  payout.completed_at = new Date();
  await this.payoutRepo.save(payout);

  // TODO: Notify seller
  console.log(`✅ Payout ${payoutId} completed`);
}

async handlePayoutFailed(payoutId: string, failureReason: string) {
  const payout = await this.payoutRepo.findOne({
    where: { stripe_payout_id: payoutId },
  });

  if (!payout) return;

  payout.status = 'failed';
  payout.failure_reason = failureReason;
  await this.payoutRepo.save(payout);

  // Refund to available balance
  await this.updateSellerBalance(payout.seller_id, payout.amount, 'add');

  // TODO: Notify seller
  console.error(`❌ Payout ${payoutId} failed: ${failureReason}`);
}
```

**Frontend Component:**

```typescript
// app/(marketplace)/wallet/withdraw/page.tsx

'use client';

import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';

export default function WithdrawPage() {
  const [balance, setBalance] = useState(0);
  const [amount, setAmount] = useState('');
  const [loading, setLoading] = useState(false);
  const router = useRouter();

  useEffect(() => {
    fetchBalance();
  }, []);

  const fetchBalance = async () => {
    const response = await fetch('/api/wallet/balance');
    const data = await response.json();
    setBalance(data.available);
  };

  const handleWithdraw = async () => {
    const amountCents = Math.round(parseFloat(amount) * 100);

    if (amountCents <= 0 || amountCents > balance) {
      alert('Invalid amount');
      return;
    }

    setLoading(true);

    try {
      await fetch('/api/wallet/withdraw', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ amount: amountCents }),
      });

      alert('✅ Withdrawal initiated! Funds will arrive in 1-3 business days.');
      router.push('/wallet');
    } catch (error) {
      alert('Failed to process withdrawal');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-md mx-auto p-8">
      <h1 className="text-2xl font-bold mb-6">Withdraw Funds</h1>

      <div className="bg-gray-50 p-4 rounded-lg mb-6">
        <p className="text-sm text-gray-600">Available Balance</p>
        <p className="text-2xl font-bold">${(balance / 100).toFixed(2)}</p>
      </div>

      <div className="mb-6">
        <label className="block text-sm font-medium mb-2">
          Withdrawal Amount ($)
        </label>
        <input
          type="number"
          step="0.01"
          min="0"
          max={balance / 100}
          value={amount}
          onChange={(e) => setAmount(e.target.value)}
          className="w-full px-4 py-2 border rounded-lg"
          placeholder="0.00"
        />
        <button
          onClick={() => setAmount((balance / 100).toString())}
          className="text-sm text-blue-600 mt-1"
        >
          Withdraw all
        </button>
      </div>

      <button
        onClick={handleWithdraw}
        disabled={loading || !amount}
        className="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 disabled:bg-gray-400"
      >
        {loading ? 'Processing...' : 'Withdraw'}
      </button>

      <p className="text-xs text-gray-500 mt-4 text-center">
        Funds will be deposited to your bank account in 1-3 business days.
      </p>
    </div>
  );
}
```

---

### **Phase 6: Webhook Management** (Day 7)

**Webhook Controller:**

```typescript
// stripe-webhook.controller.ts

@Controller('webhooks')
export class StripeWebhookController {
  constructor(
    private paymentsService: PaymentsService,
    private stripeConnectService: StripeConnectService,
  ) {}

  @Post('stripe')
  @UseGuards(StripeSignatureGuard)
  async handleStripeWebhook(
    @Headers('stripe-signature') signature: string,
    @Req() request: Request,
  ) {
    const event = request.body;

    console.log(`📨 Webhook received: ${event.type}`);

    try {
      switch (event.type) {
        // Payment events
        case 'payment_intent.succeeded':
          await this.paymentsService.handlePaymentSuccess(
            event.data.object.id
          );
          break;

        case 'payment_intent.payment_failed':
          console.error('Payment failed:', event.data.object.id);
          // TODO: Handle payment failure
          break;

        // Transfer events (escrow release)
        case 'transfer.created':
          console.log('Transfer created:', event.data.object.id);
          break;

        case 'transfer.reversed':
          console.error('Transfer reversed:', event.data.object.id);
          // TODO: Handle reversal
          break;

        // Payout events
        case 'payout.paid':
          await this.paymentsService.handlePayoutPaid(event.data.object.id);
          break;

        case 'payout.failed':
          await this.paymentsService.handlePayoutFailed(
            event.data.object.id,
            event.data.object.failure_message
          );
          break;

        // Connect account events
        case 'account.updated':
          await this.stripeConnectService.handleAccountUpdated(
            event.data.object.id
          );
          break;

        case 'account.application.deauthorized':
          console.log('Account disconnected:', event.data.object.id);
          // TODO: Handle disconnection
          break;

        // Stripe disputes (not app disputes)
        case 'charge.dispute.created':
          console.warn('Stripe dispute created:', event.data.object.id);
          // TODO: Handle credit card dispute
          break;

        default:
          console.log(`Unhandled webhook: ${event.type}`);
      }

      return { received: true };
    } catch (error) {
      console.error('Webhook error:', error);
      throw new InternalServerErrorException('Webhook processing failed');
    }
  }
}
```

**Webhook Signature Guard:**

```typescript
// guards/stripe-signature.guard.ts

@Injectable()
export class StripeSignatureGuard implements CanActivate {
  constructor(private configService: ConfigService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const signature = request.headers['stripe-signature'];
    const rawBody = request.rawBody; // Must use raw body for verification

    if (!signature) {
      throw new UnauthorizedException('Missing Stripe signature');
    }

    try {
      const stripe = new Stripe(this.configService.get('STRIPE_SECRET_KEY'));

      const event = stripe.webhooks.constructEvent(
        rawBody,
        signature,
        this.configService.get('STRIPE_WEBHOOK_SECRET')
      );

      // Attach verified event to request
      request.body = event;

      return true;
    } catch (err) {
      console.error('Webhook signature verification failed:', err.message);
      throw new UnauthorizedException('Invalid Stripe signature');
    }
  }
}
```

---

### **Phase 7: Testing Scenarios** (Day 8-9)

#### Test Cases Checklist

**✅ Buyer Journey**

1. **Successful Purchase Flow**
   - [ ] Buyer creates order
   - [ ] Payment intent created with correct amounts
   - [ ] Stripe checkout completes successfully
   - [ ] Order status updated to 'paid'
   - [ ] Payment transaction status = 'held'
   - [ ] Escrow transaction created
   - [ ] Seller notified

2. **Payment Failure**
   - [ ] Insufficient funds → Payment fails
   - [ ] Order remains 'pending'
   - [ ] Buyer notified of failure
   - [ ] Can retry payment

3. **Delivery Confirmation**
   - [ ] Buyer clicks "Confirm Delivery"
   - [ ] Funds transferred to seller
   - [ ] Payment transaction status = 'released'
   - [ ] Order status = 'completed'
   - [ ] Seller balance increased
   - [ ] Both parties notified

4. **Raise Dispute**
   - [ ] Buyer clicks "Report Issue"
   - [ ] Dispute created with status 'open'
   - [ ] Payment frozen (no auto-release)
   - [ ] Order status = 'disputed'
   - [ ] Admin notified
   - [ ] Seller notified

**✅ Seller Journey**

1. **Onboarding**
   - [ ] Seller starts onboarding
   - [ ] Stripe Connect account created
   - [ ] Redirected to Stripe onboarding flow
   - [ ] Completes identity verification
   - [ ] Returns to Prelo dashboard
   - [ ] Account status = 'active'
   - [ ] Can now receive payments

2. **Receive Payment**
   - [ ] Buyer pays for order
   - [ ] Seller sees notification
   - [ ] Balance shows pending amount
   - [ ] Payment remains in escrow

3. **Funds Released**
   - [ ] Buyer confirms delivery
   - [ ] Seller balance updated
   - [ ] Available balance increases
   - [ ] Can now withdraw

4. **Withdrawal**
   - [ ] Seller requests payout
   - [ ] Payout created in Stripe
   - [ ] Available balance decreased immediately
   - [ ] Payout status = 'pending'
   - [ ] Webhook updates to 'paid' after 1-3 days
   - [ ] Seller notified of completion

**✅ Dispute Resolution (Admin)**

1. **Full Refund**
   - [ ] Admin reviews dispute
   - [ ] Selects "Full Refund"
   - [ ] Stripe refund created
   - [ ] Buyer receives full amount
   - [ ] Seller receives nothing
   - [ ] Order status = 'refunded'
   - [ ] Both parties notified

2. **Partial Refund**
   - [ ] Admin selects "Partial Refund"
   - [ ] Enters refund amount (e.g., 50%)
   - [ ] Buyer receives partial refund
   - [ ] Seller receives remaining amount
   - [ ] Seller balance updated
   - [ ] Order status = 'completed'
   - [ ] Both parties notified

3. **No Refund**
   - [ ] Admin selects "No Refund"
   - [ ] Funds released to seller (full amount)
   - [ ] Buyer receives nothing
   - [ ] Seller balance updated
   - [ ] Order status = 'completed'
   - [ ] Both parties notified

**✅ Edge Cases**

1. **Seller Not Verified**
   - [ ] Buyer tries to pay unverified seller
   - [ ] Error: "Seller has not completed onboarding"
   - [ ] Payment blocked

2. **Insufficient Balance for Withdrawal**
   - [ ] Seller tries to withdraw more than available
   - [ ] Error: "Insufficient balance"
   - [ ] Withdrawal blocked

3. **Failed Payout**
   - [ ] Bank account invalid
   - [ ] Payout fails
   - [ ] Amount restored to available balance
   - [ ] Seller notified to update bank details

4. **Multiple Disputes**
   - [ ] Can't create second dispute on same order
   - [ ] Error: "Dispute already open"

5. **Auto-Release After X Days** (Optional)
   - [ ] If buyer doesn't confirm within 14 days
   - [ ] Funds auto-released to seller
   - [ ] Order auto-completed

---

### **Phase 8: POC Deliverables** (Day 10)

#### What You'll Have Built

**✅ Functional Features**
- Complete payment flow with Stripe Connect
- Escrow system with fund holding
- Seller onboarding and KYC
- In-app wallet with balance tracking
- Withdrawal system to bank accounts
- Dispute resolution with partial/full refunds
- Real-time webhook integration
- Transaction history

**✅ Technical Components**
- NestJS backend with 6 modules
- Next.js frontend with 8+ pages
- PostgreSQL database with 7 entities
- Stripe Connect Express integration
- RESTful API with 20+ endpoints
- Webhook handlers for 10+ events

**✅ Documentation**
- API endpoint documentation
- Database schema diagrams
- Flow diagrams for each user journey
- Test scenarios and results
- Cost breakdown
- Deployment guide

---

## 💰 Cost Analysis

### Stripe Fees Breakdown

**Per Transaction:**
- **Payment Processing**: 2.9% + $0.30 (paid by platform or buyer)
- **Connect Transfer**: Free
- **Payout to Seller**: $0.25 (Standard) or $2.00 (Instant)

**No Monthly Fees:**
- Express Connect accounts: $0/month
- Platform account: $0/month

### Example Transaction Calculation

**Scenario:** Buyer purchases item for $50 + $5 shipping

```
Buyer pays:              $55.00
Stripe processing fee:    $1.90  (2.9% + $0.30)
Platform receives:       $53.10

Platform keeps (5%):      $2.50  (5% of $50)
Seller receives:         $47.00  ($50 - $2.50 platform fee)

Seller withdraws:        $47.00
Payout fee:               $0.25
Seller gets:             $46.75
```

**Platform Revenue per Transaction:**
- Gross: $2.50 (platform fee)
- Net: $0.60 (after Stripe fees)
- **ROI: 1.1% per transaction**

### Monthly Cost Estimates

**For 1,000 transactions/month:**
- Average order value: $50
- Total GMV: $50,000
- Stripe fees: $1,750
- Platform fees: $2,500
- Net platform revenue: $750

**For 10,000 transactions/month:**
- Average order value: $50
- Total GMV: $500,000
- Stripe fees: $17,500
- Platform fees: $25,000
- Net platform revenue: $7,500

---

## 🔒 Security Considerations

### 1. Webhook Signature Verification
Always verify the `stripe-signature` header to prevent fake webhooks:

```typescript
const event = stripe.webhooks.constructEvent(
  rawBody, // Must be raw buffer, not parsed JSON
  signature,
  webhookSecret
);
```

### 2. Idempotency
Handle duplicate webhooks gracefully using idempotency keys:

```typescript
await stripe.transfers.create({
  // ...
}, {
  idempotencyKey: `order_${orderId}_release`,
});
```

### 3. Authorization
Implement strict authorization checks:

- Buyers can only confirm their own orders
- Sellers can only withdraw their own balance
- Only admins can resolve disputes
- Validate all user IDs server-side

### 4. Data Validation
Never trust client-provided amounts:

```typescript
// ❌ WRONG
const amount = req.body.amount; // Client could manipulate this

// ✅ CORRECT
const order = await getOrder(orderId);
const amount = order.total_amount; // Always fetch from database
```

### 5. Sensitive Data
Never log sensitive information:

```typescript
// ❌ WRONG
console.log('Payment:', paymentIntent);

// ✅ CORRECT
console.log('Payment ID:', paymentIntent.id);
```

### 6. Environment Variables
Store all secrets in environment variables:

```env
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
DATABASE_PASSWORD=...
```

---

## 🔑 Technical Decisions

### 1. Stripe Connect Account Type: **Express**

**Why Express?**
- ✅ Stripe handles all compliance and KYC
- ✅ Faster onboarding for sellers
- ✅ Less liability for platform
- ✅ Sellers get Stripe dashboard access
- ✅ Platform controls payment timing

**Alternative: Standard**
- More customization
- Platform handles more compliance
- Higher liability

### 2. Payment Flow Model: **Separate Charges & Transfers**

**How it works:**
1. Charge buyer → Funds go to platform Stripe account
2. Hold funds (no automatic transfer)
3. Manual transfer to seller on confirmation

**Why this model?**
- ✅ Complete control over fund timing
- ✅ Easier dispute handling
- ✅ Can do partial refunds easily
- ✅ Platform can earn interest on held funds (if desired)

**Alternative: Destination Charges**
- Funds go directly to seller (with `transfer_data`)
- Less control
- Harder to handle disputes

### 3. Platform Fee Structure: **5% + $0.50**

```typescript
const platformFeePercent = 0.05; // 5%
const platformFeeFixed = 50; // $0.50

const platformFee = Math.round(productPrice * platformFeePercent) + platformFeeFixed;
```

**Why this structure?**
- Covers Stripe processing fees
- Provides platform revenue
- Competitive with similar marketplaces
- Adjustable per seller tier (future)

### 4. Database: **PostgreSQL**

**Why PostgreSQL?**
- ✅ ACID compliance for financial transactions
- ✅ Excellent support for relationships
- ✅ JSON/JSONB support for metadata
- ✅ Robust and battle-tested
- ✅ Prisma support with type-safe queries

### 5. Escrow Timing: **Manual Release**

**Options considered:**
- Manual (buyer confirms) ← **CHOSEN**
- Auto-release after X days
- Hybrid (auto-release with option to dispute)

**Why manual release?**
- Gives buyers control
- Reduces chargebacks
- Builds trust
- Can add auto-release later as fallback

---

## 📊 Payment Flow Diagrams

### Happy Path: Successful Purchase

```
┌──────┐                ┌────────┐              ┌────────┐              ┌────────┐
│Buyer │                │ Prelo  │              │ Stripe │              │Seller  │
└──┬───┘                └───┬────┘              └───┬────┘              └───┬────┘
   │                        │                       │                       │
   │ 1. Create Order        │                       │                       │
   ├───────────────────────>│                       │                       │
   │                        │                       │                       │
   │ 2. Payment Intent      │                       │                       │
   │<───────────────────────┤                       │                       │
   │                        │ 3. Create PI          │                       │
   │                        ├──────────────────────>│                       │
   │                        │                       │                       │
   │ 4. Stripe Checkout     │                       │                       │
   ├────────────────────────┼──────────────────────>│                       │
   │                        │                       │                       │
   │                        │ 5. Webhook: PI Success│                       │
   │                        │<──────────────────────┤                       │
   │                        │                       │                       │
   │                        │ 6. Notify Seller      │                       │
   │                        ├───────────────────────┼──────────────────────>│
   │                        │                       │                       │
   │                        │   [Funds held in escrow - no transfer yet]    │
   │                        │                       │                       │
   │ 7. Seller ships item   │                       │                       │
   │<───────────────────────┼───────────────────────┼───────────────────────┤
   │                        │                       │                       │
   │ 8. Confirm Delivery    │                       │                       │
   ├───────────────────────>│                       │                       │
   │                        │ 9. Create Transfer    │                       │
   │                        ├──────────────────────>│                       │
   │                        │                       │ 10. Transfer to Seller│
   │                        │                       ├──────────────────────>│
   │                        │                       │                       │
   │                        │ 11. Update Balance    │                       │
   │                        ├───────────────────────┼──────────────────────>│
   │                        │                       │                       │
   │ 12. Leave Review       │                       │                       │
   ├───────────────────────>│                       │                       │
   │                        │                       │                       │
   │                        │                       │ 13. Seller Withdraws  │
   │                        │                       │<──────────────────────┤
   │                        │                       │                       │
   │                        │                       │ 14. Payout to Bank    │
   │                        │                       ├──────────────────────>│
   │                        │                       │                       │

Status Flow:
Order:    pending → paid → shipped → delivered → completed
Payment:  pending → held → released
Escrow:   held → released
Balance:  pending → available → withdrawn
```

### Dispute Flow: Full Refund

```
┌──────┐                ┌────────┐              ┌────────┐              ┌────────┐
│Buyer │                │ Admin  │              │ Stripe │              │Seller  │
└──┬───┘                └───┬────┘              └───┬────┘              └───┬────┘
   │                        │                       │                       │
   │ 1. Raise Dispute       │                       │                       │
   ├───────────────────────>│                       │                       │
   │                        │                       │                       │
   │                        │ 2. Notify Admin       │                       │
   │                        │<──────────────────────┤                       │
   │                        │                       │                       │
   │                        │ 3. Review Evidence    │                       │
   │                        ├───────────────────────>                       │
   │                        │                       │                       │
   │                        │ 4. Decide: Full Refund│                       │
   │                        ├──────────────────────>│                       │
   │                        │                       │                       │
   │ 5. Refund Processed    │                       │                       │
   │<───────────────────────┼───────────────────────┤                       │
   │                        │                       │                       │
   │                        │ 6. Notify Seller      │                       │
   │                        ├───────────────────────┼──────────────────────>│
   │                        │                       │                       │

Status Flow:
Order:    disputed → refunded
Payment:  held → refunded
Escrow:   held → refunded
Dispute:  open → resolved (full_refund)
```

### Dispute Flow: Partial Refund

```
┌──────┐                ┌────────┐              ┌────────┐              ┌────────┐
│Buyer │                │ Admin  │              │ Stripe │              │Seller  │
└──┬───┘                └───┬────┘              └───┬────┘              └───┬────┘
   │                        │                       │                       │
   │ 1. Raise Dispute       │                       │                       │
   ├───────────────────────>│                       │                       │
   │                        │                       │                       │
   │                        │ 2. Decide: 50% Refund │                       │
   │                        ├──────────────────────>│                       │
   │                        │                       │                       │
   │ 3. Refund $25          │                       │                       │
   │<───────────────────────┼───────────────────────┤                       │
   │                        │                       │                       │
   │                        │ 4. Transfer $22.50    │                       │
   │                        │                       ├──────────────────────>│
   │                        │                       │                       │

Status Flow:
Order:    disputed → completed
Payment:  held → partially_refunded
Escrow:   held → partially_refunded
Dispute:  open → resolved (partial_refund)
```

---

## 🚀 Next Steps

### 1. Confirm Plan
- Review this document
- Clarify any questions
- Approve or request changes

### 2. Environment Setup
```bash
# Create Stripe test account
# Visit: https://dashboard.stripe.com/register

# Enable Stripe Connect
# Visit: https://dashboard.stripe.com/connect/accounts/overview

# Generate API keys
# Visit: https://dashboard.stripe.com/test/apikeys

# Set up webhook endpoint
# Visit: https://dashboard.stripe.com/test/webhooks
```

### 3. Project Initialization
```bash
# Backend
npx @nestjs/cli new stripe-poc-backend
cd stripe-poc-backend
npm install stripe @prisma/client
npm install -D prisma
npx prisma init

# Frontend
npx create-next-app@latest stripe-poc-frontend --typescript
cd stripe-poc-frontend
npm install @stripe/stripe-js @stripe/react-stripe-js
```

### 4. Development Phases
Follow the 10-day implementation plan outlined above, working through each phase sequentially.

### 5. Testing & Validation
Use Stripe test cards to validate all scenarios:
- Success: `4242 4242 4242 4242`
- Decline: `4000 0000 0000 0002`
- 3D Secure: `4000 0025 0000 3155`

### 6. Documentation
Document all API endpoints, flows, and deployment steps for production readiness.

---

## 📞 Support & Resources

**Stripe Documentation:**
- [Stripe Connect Guide](https://stripe.com/docs/connect)
- [Payment Intents API](https://stripe.com/docs/api/payment_intents)
- [Webhooks Guide](https://stripe.com/docs/webhooks)
- [Testing Guide](https://stripe.com/docs/testing)

**POC Contacts:**
- Backend Lead: [Your Name]
- Frontend Lead: [Your Name]
- Stripe Support: support@stripe.com

---

**Last Updated:** 2025-10-15
**Version:** 1.0
**Status:** Ready for Implementation

---

## ✅ Ready to Start?

This POC plan provides a complete roadmap for building an escrow-based marketplace payment system. Once approved, we can begin Phase 1: Project Setup.

Let's build this! 🚀
