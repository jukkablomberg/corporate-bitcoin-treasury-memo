# Section 7 · Operational Playbook

**Audience:** CFO, treasurer, head of treasury operations, internal audit. **Length:** 3–4 pages. **Tone:** procedural, checklist-style.

## Purpose of this section

The operational playbook converts the board decision into a runnable process. It produces the treasury policy amendment, the authorised-signatory structure, the acquisition protocol, the quarterly reporting cadence, and the unwind protocol.

## 1. Treasury policy amendment

Draft the policy amendment as a clean insert into the company's existing treasury policy document. Recommended structure:

```
SECTION X — DIGITAL ASSET RESERVE ALLOCATION

X.1 Scope. The company may hold Bitcoin (BTC) as a strategic reserve
asset up to a maximum of [X.X]% of total treasury, measured at quarter-end
mark-to-market in EUR.

X.2 Authorised assets. Bitcoin (BTC) only. No other digital asset class
may be acquired under this policy without a separate board resolution.

X.3 Acquisition. Acquisitions shall be made in equal monthly tranches
over a window of not less than [N] months, executed at the
volume-weighted average price (VWAP) of the trading day, via the
approved acquisition counterparty.

X.4 Custody. Holdings shall be custodied with [Primary Custodian] as the
primary and [Fallback Custodian] as the fallback. No holdings shall
exist outside these custodians.

X.5 Authorised signatories. Acquisitions and disposals require dual
authorisation by the CFO and one of [Treasurer, Controller]. Withdrawals
from custody require triple authorisation as specified in the custody
addendum.

X.6 Reporting. Position, cost base, and mark-to-market shall be reported
to the audit committee quarterly. Any single-day mark-to-market drawdown
exceeding 20% triggers an ad-hoc audit committee notification.

X.7 Unwind. The board may approve a full or partial unwind at any time.
A 20% peak-to-trough decline at month-end triggers an automatic
audit committee review of the policy. Forced unwind conditions are
defined in Section X.8.
```

## 2. Authorised-signatory structure

| Role | Acquisition | Disposal | Custodian withdrawal |
|---|---|---|---|
| CFO | Required signer | Required signer | Required signer (1 of 3) |
| Treasurer | Required signer | Required signer | Required signer (2 of 3) |
| Controller | — | — | Required signer (3 of 3) |
| Audit Committee Chair | Notified | Notified | Notified |

This structure is illustrative; adjust to fit the company's existing four-eyes principle and segregation-of-duties controls.

## 3. Acquisition protocol

Each monthly tranche follows the same protocol:

1. Treasurer initiates acquisition instruction at T-2 business days.
2. CFO countersigns at T-1.
3. Acquisition executed at T+0 against VWAP at the agreed counterparty.
4. Settlement to custodian at T+1.
5. Custodian confirmation logged to treasury system at T+1.
6. Internal reconciliation completed at T+2.

## 4. Quarterly reporting cadence

| Activity | Owner | Due |
|---|---|---|
| Mark-to-market reconciliation | Controller | Q+5 business days |
| Internal audit review | Internal Audit | Q+15 business days |
| Audit Committee report | CFO | Q+20 business days |
| External auditor confirmation | External auditor | Q+25 business days |
| Quarterly disclosure (if material) | IR | Per MAR timeline |

## 5. Unwind protocol

The unwind protocol is the section the audit committee most cares about. It must be specific.

- **Voluntary unwind.** Board resolution, 30-day execution window, equal daily tranches.
- **Drawdown-triggered review.** A peak-to-trough decline of 20% at any month-end triggers an audit committee review within 30 days. The review may confirm the policy, reduce the cap, or recommend an unwind.
- **Forced unwind conditions.** Specified in advance. Examples: covenant breach, custodian regulatory failure, change in IFRS treatment materially adverse to the company.

## 6. Documentation deliverables

This section produces, as annexes, the following documents:

- Treasury Policy Amendment, draft form
- Authorised-Signatory Resolution, draft form for board approval
- Custody Addendum, draft form
- Acquisition Protocol SOP
- Quarterly Reporting Calendar
- Unwind Protocol SOP

Each is templatable. None should reach the board in placeholder form.

## Common drafting failures

- Producing a policy without an explicit cap. The cap is the discipline.
- Producing a signatory matrix that does not match the company's existing four-eyes principle. Boards reject inconsistencies.
- Omitting the unwind protocol. Boards approve allocations on the strength of the unwind protocol, not the acquisition protocol.
- Treating the reporting cadence as IR's problem. Treasury operations owns it.
