# ⚡ Verification of Boolean Theorems Using Logic Gates

<p align="center">
  <img src="https://img.shields.io/badge/Digital_Electronics-Experiment_01-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Boolean_Algebra-12_Theorems-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

<p align="center">
  <b>Digital Electronics Laboratory</b><br>
  Verification of Boolean Algebra Laws using Digital Logic Gates and Truth Tables.
</p>

---

## 🎯 Aim

To verify the fundamental Boolean Algebra theorems using digital logic gates and truth tables.

## 🧰 Components Required

- Digital Logic Trainer Kit
- AND Gate
- OR Gate
- NOT Gate
- NAND Gate
- NOR Gate
- Connecting Wires

---

# 📚 Boolean Algebra Theorems

## 1. Identity Law

**Boolean Expressions**

- A + 0 = A
- A · 1 = A

**Circuit Diagram – OR Operation**

```mermaid
flowchart LR
 A[A] --> OR{{OR Gate}}
 Z[0] --> OR
 OR --> O[Output A]
```

**Truth Table**

| A | A + 0 | A · 1 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 1 | 1 |

## 2. Null / Dominance Law

**Boolean Expressions**

- A + 1 = 1
- A · 0 = 0

**Circuit Diagram**

```mermaid
flowchart LR
 A[A] --> OR{{OR Gate}}
 B[1] --> OR
 OR --> O[Output 1]
```

**Truth Table**

| A | A + 1 | A · 0 |
|---|---|---|
| 0 | 1 | 0 |
| 1 | 1 | 0 |

## 3. Idempotent Law

**Boolean Expressions**

- A + A = A
- A · A = A

**Circuit Diagram**

```mermaid
flowchart LR
 A[A] --> OR{{OR Gate}}
 A --> OR
 OR --> O[Output A]
```

**Truth Table**

| A | A + A | A · A |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 1 | 1 |

## 4. Complement Law

**Boolean Expressions**

- A + A' = 1
- A · A' = 0

**Circuit Diagram**

```mermaid
flowchart LR
 A[A] --> OR{{OR Gate}}
 A --> NOT[NOT Gate]
 NOT --> OR
 OR --> O[Output 1]
```

**Truth Table**

| A | A' | A + A' | A · A' |
|---|---|---|---|
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |

## 5. Involution Law

**Boolean Expression**

- (A')' = A

**Circuit Diagram**

```mermaid
flowchart LR
 A[A] --> N1[NOT Gate]
 N1 --> N2[NOT Gate]
 N2 --> O[Output A]
```

**Truth Table**

| A | A' | (A')' |
|---|---|---|
| 0 | 1 | 0 |
| 1 | 0 | 1 |

## 6. Commutative Law

**Boolean Expressions**

- A + B = B + A
- A · B = B · A

**Circuit Diagram**

```mermaid
flowchart LR
 A[A] --> G1{{OR Gate}}
 B[B] --> G1
 G1 --> O1[LHS]
 B --> G2{{OR Gate}}
 A --> G2
 G2 --> O2[RHS]
```

**Truth Table**

| A | B | A+B | B+A | AB | BA |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 |

## 7. Associative Law

**Boolean Expressions**

- (A+B)+C = A+(B+C)
- (AB)C = A(BC)

**Circuit Diagram – OR Operation**

```mermaid
flowchart LR
 A[A] --> G1{{OR Gate}}
 B[B] --> G1
 G1 --> G2{{OR Gate}}
 C[C] --> G2
 G2 --> O[Output]
```

**Truth Table**

| A | B | C | (A+B)+C | A+(B+C) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 |

## 8. Distributive Law

**Boolean Expressions**

- A(B+C) = AB+AC
- A+BC = (A+B)(A+C)

**Circuit Diagram – First Expression**

```mermaid
flowchart LR
 B[B] --> OR{{OR Gate}}
 C[C] --> OR
 OR --> AND{{AND Gate}}
 A[A] --> AND
 AND --> O[Output]
```

**Truth Table**

| A | B | C | A(B+C) | AB+AC |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 |

## 9. Absorption Law

**Boolean Expressions**

- A+AB = A
- A(A+B) = A

**Circuit Diagram**

```mermaid
flowchart LR
 A[A] --> AND{{AND Gate}}
 B[B] --> AND
 AND --> OR{{OR Gate}}
 A --> OR
 OR --> O[Output A]
```

**Truth Table**

| A | B | A+AB | A(A+B) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 |

## 10. De Morgan's First Law

**Boolean Expression**

- (A+B)' = A'B'

**Circuit Diagram**

```mermaid
flowchart LR
 A[A] --> OR{{OR Gate}}
 B[B] --> OR
 OR --> NOT[NOT Gate]
 NOT --> O[LHS]
```

**Truth Table**

| A | B | (A+B)' | A'B' |
|---|---|---|---|
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 |

## 11. De Morgan's Second Law

**Boolean Expression**

- (AB)' = A'+B'

**Circuit Diagram**

```mermaid
flowchart LR
 A[A] --> AND{{AND Gate}}
 B[B] --> AND
 AND --> NOT[NOT Gate]
 NOT --> O[LHS]
```

**Truth Table**

| A | B | (AB)' | A'+B' |
|---|---|---|---|
| 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |

## 12. Redundancy Law

**Boolean Expressions**

- A+A'B = A+B
- A(A'+B) = AB

**Circuit Diagram – First Expression**

```mermaid
flowchart LR
 A[A] --> NOT[NOT Gate]
 NOT --> AND{{AND Gate}}
 B[B] --> AND
 AND --> OR{{OR Gate}}
 A --> OR
 OR --> O[Output]
```

**Truth Table**

| A | B | A+A'B | A+B |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 |

---

# 🔬 General Verification Procedure

1. Construct the circuit for the Left-Hand Side (LHS).
2. Construct the circuit for the Right-Hand Side (RHS).
3. Apply all possible input combinations.
4. Observe and record the output values.
5. Compare the outputs of LHS and RHS.
6. Verify that both outputs are identical.

## 📊 Verification Summary

| Parameter | Description |
|---|---|
| Total theorems | 12 |
| Single input combinations | 2 |
| Two input combinations | 4 |
| Three input combinations | 8 |
| Verification method | Truth Table |
| Logic elements | AND, OR, NOT |

## ✅ Result

Thus, the Boolean Algebra theorems were verified using digital logic gates and truth tables. The outputs of the Left-Hand Side and Right-Hand Side were found to be identical for all possible input combinations.

## 📖 Learning Outcomes

- Understand the fundamental laws of Boolean Algebra.
- Identify and use basic digital logic gates.
- Construct logic circuits from Boolean expressions.
- Prepare and analyse truth tables.
- Verify Boolean expressions using logical operations.

---

<p align="center">
  <b>Created by Hansika</b><br>
  Computer Science and Engineering<br>
  <i>Digital Electronics Laboratory – Experiment 01</i>
</p>
