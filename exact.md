# `exact` Scheme

Enables fixed-amount Nano (XNO) payments over x402 protocol

[![x402](https://img.shields.io/badge/protocol-x402-0066ff?style=flat-square)](https://www.x402.org)
[![Nano](https://img.shields.io/badge/crypto-Nano-4fc0d0?style=flat-square&logo=nano)](https://nano.org)

## Components
- **`Client`** - Controls the payer's Nano wallet, capable of generating and signing send state blocks to pay for a resource.  
- **`Resource Server`** - Defines payment requirements of a resource, and delivers the resource to **`Client`** on successful payment.  
- **`Facilitator`** - Service that verifies and/or settles payments (performed by a third-party or the **`Resource Server`** itself).

## Flow

The high-level flow for the `exact` scheme is as follows:

1. **`Client`** sends an HTTP request to the **`Resource Server`** for a resource.
2. **`Resource Server`** responds with a `402 Payment Required` status, including `PaymentRequirements`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) in a `PAYMENT-REQUIRED` header specifying the `exact` scheme, network `nano:mainnet`, asset `XNO`, account to `payTo`, and `amount` (in raw units).
3. **`Client`** constructs and signs a **send state block**[[2]](https://docs.nano.org/protocol-design/blocks/#state-blocks) for the exact transfer, and places it inside a `PaymentPayload`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md).
4. **`Client`** resends the request to **`Resource Server`** with the `PaymentPayload`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) attached within `PAYMENT-SIGNATURE` header.
5. **`Resource Server`** forwards the `PaymentPayload`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) to the **`Facilitator`** for verification.
6. Upon verification, the **`Resource Server`** requests settlement of the `PaymentPayload`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) from the **`Facilitator`**.
7. **`Facilitator`** executes the settlement (e.g., broadcasts the state send block contained within the `PaymentPayload`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) to the Nano network and waits for confirmation).
8. **`Facilitator`** communicates the confirmation hash back to the **`Resource Server`** to be included in `PAYMENT-RESPONSE`[[3]](https://github.com/coinbase/x402/blob/main/specs/transports-v1/http.md#settlement-response-delivery) header.
9. **`Resource Server`** delivers the paid resource to the **`Client`** along with `PAYMENT-RESPONSE`[[3]](https://github.com/coinbase/x402/blob/main/specs/transports-v1/http.md#settlement-response-delivery) header.

## Flow (simplified)

```text
Client ──► Resource Server
           │
           └─ 402 Payment Required + PAYMENT-REQUIRED header
           │
Client ──► creates Nano send block (via @x402nano/helper module)
           │
Client ──► Resource Server (re-request with PAYMENT-SIGNATURE header)
           │
Resource Server ──► Facilitator (/verify)
           │
Resource Server ──► Facilitator (/settle) ──► Nano network
           │
           └─ 200 OK + PAYMENT-RESPONSE header + content ──► Client
```

## `PaymentRequirements`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) schema for `exact` (`PAYMENT-REQUIRED` Header)

Included within the `PAYMENT-REQUIRED` header returned to the `Client` from the `Resource Server`.

Example:

```json
{
  "x402Version": 2,
  "error": "PAYMENT-SIGNATURE header is required",
  "resource": {
    "url": "https://example.com/api/data",
    "description": "Access to protected API endpoint",
    "mimeType": "application/json"
  },
  "accepts": [
    {
      "scheme": "exact",
      "network": "nano:mainnet",
      "amount": "10000000000000000000000000000",
      "asset": "XNO",
      "payTo": "nano_1.....",
      "maxTimeoutSeconds": 60
    }
  ],
  "extensions": {}
}
```

## `PaymentPayload`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) schema for `exact` (`PAYMENT-SIGNATURE` Header)

**`Client`** includes `PaymentPayload`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) inside a base64-encoded `PAYMENT-SIGNATURE` header:

```json
{
  "x402Version": 2,
  "resource": {
    "url": "https://example.com/api/data",
    "description": "Access to protected API endpoint",
    "mimeType": "application/json"
  },
  "accepted": {
    "scheme": "exact",
    "network": "nano:mainnet",
    "amount": "10000000000000000000000000000",
    "asset": "XNO",
    "payTo": "nano_1.....",
    "maxTimeoutSeconds": 60
  },
  "payload": {
    "block": {
      "type": "state",
      "account": "nano_3qgmh14nwztqw4wmcdzy4xpqeejey68chx6nciczwn9abji7ihhum9qtpmdr",
      "previous": "F47B23107E5F34B2CE06F562B5C435DF72A533251CB414C51B2B62A8F63A00E4",
      "representative": "nano_1hza3f7wiiqa7ig3jczyxj5yo86yegcmqk3criaz838j91sxcckpfhbhhra1",
      "balance": "1000000000000000000000",
      "link": "19D3D919475DEED4696B5D13018151D1AF88B2BD3BCFF048B45031C1F36D1858",
      "link_as_account": "nano_3ah94brzdm3e5nzzpstzcyxgkddt3ydgzi4478jshawrh7gtof5sb8twxqxt",
      "signature": "3BFBA64A775550E6D49DF1EB8EEC2136DCD74F....77FFF15FD11E6E2162A1714731B743D1E941FA4560A",
      "work": "ffffffd2e1234567"
    }
  }
  "extensions": {}
}
```

The payload field of the `PAYMENT-SIGNATURE` header must follow the following schema: 

```json
{ 
  block: ...
}
```

- `block`: The full contents of the Nano **send state block**[[2]](https://docs.nano.org/protocol-design/blocks/#state-blocks) which authorizes the transfer of raw units on the Nano network. It's recommended to use a  [block creation library](https://hub.nano.org/developer-tools/block-management/41) for your given language to create the block.



## Verification

To verify a payment in the `exact` scheme, the **`Facilitator`** must perform most if not all of the following verifications:

1. Verify that the Nano account at `payload.block.account` has the balance to cover `amount` in `PaymentRequirements`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md). Use Nano node RPC `account_balance`'s `balance` field to get up-to-date balance information.
2. Verify the decremented amount (previous balance - new balance) in `payload.block.balance` is exactly equal to `amount` in `PaymentRequirements`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md).
3. Verify that when `payload.block.link` is decoded as a Nano account address, it exactly matches **`Resource Server`**'s `payTo` address specified in the `PaymentRequirements`[[1]](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md).
4. Verify the entire `payload.block` using `payload.block.account`'s derived public key.
5. Verify the `payload.block.work` field is valid (note: don't regenerate the work, only verify the format).

**`Resource Server`** sends POST request to endpoint `/verify` of **`Facilitator`** with:

```json
{
  "paymentPayload": {
    /* PaymentPayload schema */
  },
  "paymentRequirements": {
    /* PaymentRequirements schema */
  }
}
```

### Successful Verification Response

```json
{
  "isValid": true,
  "payer": "nano_3qgmh14nwztqw4wmcdzy4xpqeejey68chx6nciczwn9abji7ihhum9qtpmdr" // address that signed the send block  
}
```

### Error Response

```json
{
  "isValid": false,
  "invalidReason": "insufficient_funds",
  "payer": "nano_3qgmh14nwztqw4wmcdzy4xpqeejey68chx6nciczwn9abji7ihhum9qtpmdr"
}
```

## Settlement

The **`Facilitator`**:
1. Broadcasts the block using `process` RPC
2. Waits for confirmation

**`Resource Server`** sends POST request to endpoint `/settle` of **`Facilitator`** with:

```json
{
  "paymentPayload": {
    /* PaymentPayload schema */
  },
  "paymentRequirements": {
    /* PaymentRequirements schema */
  }
}
```

### Successful Settlement Response

```json
{
  "success": true,
  "payer": "nano_3qgmh14nwztqw4wmcdzy4xpqeejey68chx6nciczwn9abji7ihhum9qtpmdr", // address that signed the send block
  "transaction": "FA1282.....", // hash of the confirmed send block
  "network": "nano:mainnet"
}
```

### Error Response

```json
{
  "success": false,
  "errorReason": "error_insufficient_funds",
  "payer": "nano_3qgmh14nwztqw4wmcdzy4xpqeejey68chx6nciczwn9abji7ihhum9qtpmdr",
  "transaction": "",
  "network": "nano:mainnet"
}
```

The **`Resource Server`** base64-encodes the Settlement Response and sends it to **`Client`** in an `PAYMENT-RESPONSE`[[3]](https://github.com/coinbase/x402/blob/main/specs/transports-v1/http.md#settlement-response-delivery) header:

```json
HTTP/1.1 200 OK
Content-Type: application/json
PAYMENT-RESPONSE: eyJzdWNjZXNzI.....I2NiJ9

{
  "data": "paid resource response data",
  "timestamp": "2025-11-15T10:30:00Z"
}
```


## Fork protection (recommended practice for a **`Resource Server`**)

It is recommended that the **`Resource Server`** temporarily stores the `block.previous` value of any ongoing verification / settlement attempt. If any further payment attempt reaches the **`Resource Server`** with the same `block.previous` it should reject it. Once the ongoing payment attempt is verified and settled, the **`Resource Server`** no longer needs to store the `block.previous` value.

This practice prevents accidental or malicious fork submission. Forks are blocks with the same `previous` value (also known as **frontier**).

## Reference
- [1] **X402 Protocol Specification (V2)** - https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md
- [2] **Nano Documentation -> State Blocks** - https://docs.nano.org/protocol-design/blocks/#state-blocks
- [3] **x402 Transport: HTTP -> Settlement Response Delivery** - https://github.com/coinbase/x402/blob/main/specs/transports-v2/http.md#settlement-response-delivery