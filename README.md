# Proto Generated Code

Automatically generated Protocol Buffer Go code from `proto-contracts` repository.

## Structure

```
.
├── payment/
│   └── v1/
│       ├── payment.pb.go
│       └── payment_grpc.pb.go
└── order/
    └── v1/
        ├── order.pb.go
        └── order_grpc.pb.go
```

## Auto-Generation

This repository is automatically populated by GitHub Actions from `proto-contracts` whenever `.proto` files change.

**Source Repository**: https://github.com/kazdreamm/proto-contracts

## Usage

### In Go Services

```bash
go get github.com/kazdreamm/proto-generated
```

```go
import (
    paymentv1 "github.com/kazdreamm/proto-generated/payment/v1"
    orderv1 "github.com/kazdreamm/proto-generated/order/v1"
)

// Use generated types and interfaces
client := paymentv1.NewPaymentServiceClient(conn)
response, err := client.ProcessPayment(ctx, &paymentv1.PaymentRequest{...})
```

## Notes

- **DO NOT** manually edit files in this repository
- Files are auto-generated and will be overwritten
- Update contracts in `proto-contracts` repository only

---

**Auto-generated**: GitHub Actions  
**Course**: Advanced Programming 2 (Assignment 2)
