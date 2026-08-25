# ConfGroup — Tamarin Models

This repository contains the Tamarin models used for the formal security analysis of **ConfGroup**. The protocol is decomposed into five models corresponding to its main protocol procedures:

1. group-key establishment;
2. hierarchical key confirmation;
3. member join;
4. member leave; and
5. group-key update.

The models are analyzed under the standard Dolev–Yao adversary model. Cryptographic operations are modeled symbolically using Tamarin's built-in theories for Diffie–Hellman, hashing, and digital signatures as required by each protocol phase.

## Repository Structure

```text
.
├── Group_key_establishment.spthy
├── ConfGroup_Hierarchical_Confirmation_n4.spthy
├── ConfGroup_Member_join.spthy
├── ConfGroup_Join_Backward_Secrecy.spthy
├── ConfGroup_Member_leave.spthy
├── ConfGroup_Leave_Forward_Secrecy.spthy
└── ConfGroup_Group-key_update.spthy
```

The main protocol analysis is organized into the following five parts.

## 1. Group-Key Establishment

**Model**

```text
Group_key_establishment.spthy
```

This model captures the initial TGDH-based group-key establishment procedure. Participants are organized according to the group-key tree and iteratively derive subgroup secrets until the final group key is obtained.

The model uses Tamarin's symbolic Diffie–Hellman theory to represent the tree-based key derivation.

### Verified Property

**Group-key secrecy**

The established group key must remain unknown to the adversary.

```text
key_secrecy
```

---

## 2. Hierarchical Key Confirmation

**Model**

```text
ConfGroup_Hierarchical_Confirmation_n4.spthy
```

This model captures the hierarchical confirmation mechanism executed after group-key establishment.

The modeled hierarchy consists of four members, two cluster headers, and one tree root:

```text
              TR
            /    \
          CH1    CH2
         /  \    /  \
        P1  P2  P3  P4
```

Each member first generates a **Member Attestation Evidence Message (MAEM)**. The corresponding cluster header verifies the member evidence and generates a **Cluster Attestation Evidence Message (CAEM)**. The tree root verifies the CAEMs and produces the final **Group Attestation Evidence Message (GAEM)**.

Each group member independently reconstructs the authenticated group state and accepts the result only after successfully verifying the tree-root signature.

### Verified Properties

**Protocol reachability**

```text
hierarchical_confirmation_reachable
```

This lemma verifies that a valid execution of the complete hierarchical confirmation procedure exists.

**Group confirmation**

```text
group_confirmation
```

This lemma verifies that successful hierarchical confirmation implies that all four members have generated their member evidence and have locally accepted the same authenticated group state before the confirmation procedure completes.

---

## 3. Member Join

### Main Join Model

**Model**

```text
ConfGroup_Member_join.spthy
```

The model considers a fixed **3 → 4 member** TGDH join operation.

Before the join:

```text
             Root
            /    \
          N12     P3
         /   \
       P1     P2
```

Member `P4` joins the group and `P3` acts as the sponsor.

After the join:

```text
             Root'
            /     \
          N12      N34
         /  \      /  \
       P1   P2    P3   P4
```

The joining member generates a fresh Diffie–Hellman contribution and sends a signed `JoinRequest`. After verifying the request, the sponsor refreshes its own contribution, reconstructs the affected key-tree branch, and broadcasts a signed `JoinTreeUpdate`.

The remaining members verify the update and independently compute the new group key.

### Verified Properties

**Join reachability**

```text
member_join_reachable
```

A valid execution exists in which the member join completes successfully.

**Post-join group-key agreement**

```text
member_join_group_key_agreement
```

If the join completes, all four members must previously have computed the same new group key for the same membership epoch.

### Backward-Secrecy Model

**Model**

```text
ConfGroup_Join_Backward_Secrecy.spthy
```

A separate model is used for the backward-secrecy analysis. It focuses only on the information relevant to key derivation and omits the signature-validation procedures already covered by the main join model.

After `P4` successfully joins the group, its post-join private DH exponent is explicitly revealed to the adversary.

### Verified Properties

**Reveal-scenario reachability**

```text
joiner_state_reveal_reachable
```

This lemma ensures that the modeled compromise scenario is reachable and prevents the secrecy result from holding vacuously.

**Backward secrecy**

```text
member_join_backward_secrecy
```

Even after the newly admitted member's private DH contribution is revealed, the adversary cannot derive the group key established before that member joined.

---

## 4. Member Leave

### Main Leave Model

**Model**

```text
ConfGroup_Member_leave.spthy
```

The model considers a fixed **4 → 3 member** TGDH leave operation.

Before the leave:

```text
             Root
            /    \
          N12     N34
         /  \     /  \
       P1   P2   P3   P4
```

Member `P4` leaves the group and `P3` acts as the sponsor.

After the leave:

```text
             Root'
            /     \
          N12      P3
         /  \
       P1   P2
```

The leaving member sends a signed `LeaveRequest`. After verifying the request, the sponsor refreshes its DH contribution and generates a signed `LeaveTreeUpdate`.

The surviving members verify this update and independently derive the new group key.

### Verified Properties

**Leave reachability**

```text
member_leave_reachable
```

A valid execution exists in which the leave procedure successfully completes.

**Post-leave group-key agreement**

```text
member_leave_group_key_agreement
```

If the leave procedure completes, all surviving members must previously have computed the same new group key.

### Forward-Secrecy Model

**Model**

```text
ConfGroup_Leave_Forward_Secrecy.spthy
```

A dedicated model is used to analyze forward secrecy after member removal.

After the leave procedure completes, the former member is allowed to retain and reveal its previous DH contribution and the old group key. The adversary also has access to the public blinded-key information before and after the leave.

### Verified Properties

**Reveal-scenario reachability**

```text
leaver_state_reveal_reachable
```

This lemma verifies that the modeled post-leave compromise scenario is reachable.

**Forward secrecy**

```text
member_leave_forward_secrecy
```

Even with the former member's retained state and the public protocol transcript, the adversary cannot derive the new group key established after the member leaves.

---

## 5. Group-Key Update

**Model**

```text
ConfGroup_Group-key_update.spthy
```

This model considers a four-member group with a fixed TGDH topology:

```text
              Root
            /      \
          N12      N34
         /  \      /  \
       P1   P2    P3   P4
```

Member `P4` refreshes its DH contribution while the group membership and tree topology remain unchanged.

`P4` derives a new leaf blinded key and a new blinded key for subtree `N34`, and then broadcasts a signed `KeyTreeUpdate`.

Members `P1`, `P2`, and `P3` verify the signed update and independently compute the updated group key. `P3`, as the sibling of `P4`, additionally verifies the consistency of the updated `N34` blinded key.

### Verified Properties

**Update reachability**

```text
group_key_update_reachable
```

A valid execution exists in which the group-key update successfully completes.

**Updated-key agreement**

```text
group_key_update_agreement
```

Successful completion implies that all four members have independently computed the same updated group key.

**Updated-key secrecy**

```text
updated_group_key_secrecy
```

The updated group key remains unknown to the adversary.

---

## Verification Summary

| Protocol phase                | Main security properties                                        |
| ----------------------------- | --------------------------------------------------------------- |
| Group-key establishment       | Group-key secrecy                                               |
| Hierarchical key confirmation | Group-key agreement                                             |
| Member join                   | Backward secrecy                                                |
| Member leave                  | Forward secrecy                                                 |
| Group-key update              | Updated-key secrecy                                             |

## Running the Models

Individual lemmas can be verified with Tamarin using:

```bash
tamarin-prover <model>.spthy --prove=<lemma>
```

To verify all lemmas contained in a model:

```bash
tamarin-prover <model>.spthy --prove
```

The interactive mode can also be started with:

```bash
tamarin-prover interactive .
```

and the generated web interface can then be used to inspect protocol executions, proof states, and attack traces.

## Notes on Model Decomposition

The complete ConfGroup protocol is intentionally represented by multiple Tamarin models rather than a single monolithic model.

The establishment, hierarchical confirmation, member join, member leave, and key-update procedures involve different state transitions and security objectives. Separating them makes the corresponding assumptions and security lemmas explicit and reduces unnecessary interactions between unrelated protocol phases.

For member join and member leave, the backward- and forward-secrecy analyses are further isolated into dedicated models. The authentication of protocol update messages is verified in the corresponding main model, while the secrecy-specific model focuses on the information available to the adversary after the modeled state reveal.

This decomposition allows the analysis to cover both normal protocol execution and post-membership-change secrecy properties while keeping the symbolic state space manageable.

