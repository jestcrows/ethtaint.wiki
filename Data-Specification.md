The ethtaint program uses this data.

# Summary

| Name | Description |
| ---- | ----------- |
| Amount | Stored in unit of account wei. |
| Address | An address. Can participate in transactions. |
| TransactionHash | Serves as a transaction identifier. |
| Transaction | A transaction. |
| Block | A block. Contains transactions. |
| Taint | A taint item. Spreads from source to all descendant transaction targets. |

# Amount

An amount of ETH. Stored in unit of account wei.

# Address

An address. Can participate in transactions.

**Attributes**

| Name | Primitive | Semantics | Presence | Description |
| ---- | --------- | --------- | -------- | ----------- |
| `hex` | String | Ethereum address. | Required | Hexadecimal representation. |
| `taints` | List of Ref | Taint | Optional | All collected taint. |
| `tainted` | Boolean | | Required | Has any taint. |

# TransactionHash

Hash of a transaction. Serves as a transaction identifier.

# Transaction

A transaction.

**Attributes**

| Name | Primitive | Semantics | Presence | Description |
| ---- | --------- | --------- | -------- | ----------- |
| `block` | Ref | Block | | Containing block. |
| `hash` | Ref | TransactionHash | | Identifier. |
| `from` | Ref | Address | | Source address. |
| `to` | Ref | Address | | Target address. |
| `amount` | Ref | Amount | Required | Amount transferred. |
| `taints` | List of Ref | Taint | Required | Propagated taint. |
| `tainted` | Boolean | | Required | Propagated any taint. |

# Block

A block. Contains transactions.

**Attributes**

| Name | Primitive | Semantics | Presence | Description |
| ---- | --------- | --------- | -------- | ----------- |
| `number` | Number | Integer | Required | Block number. |
| `transactions` | List of Ref | Transaction | Required | Contained taint-propagating transactions. |

# Taint

A taint item. Spreads from source to all descendant transaction targets.

**Attributes**

| Name | Primitive | Semantics | Presence | Description |
| ---- | --------- | --------- | -------- | ----------- |
| `source` | Ref | Address | Required | Source of taint. |
| `recipients` | List of Ref | Address | Required | Recipients of taint. Excludes source. |
| `addresses` | List of Ref | Address | Required | All tainted addresses. Includes source. |
| `transactions` | List of Ref | Transaction | Required | Transactions that propagated taint. |