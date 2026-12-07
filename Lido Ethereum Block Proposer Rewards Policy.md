# Lido on Ethereum Standard Node Operator Protocol – Block Proposals

```markdown!
STATUS: V4.5
```

## A – Purpose
This Standard Node Operator Protocol (SNOP) outlines 
- the standards, Auxiliary Proposer Mechanisms (APMs, see [Appendix A](#appendix-a--ethereum-standards-auxiliary-proposer-mechanisms--infrastructure)) and infrastructure available for block proposals in Ethereum, 
- the rules around the usage of this SNOP, 
- the considerations that guide the expectations of the Lido on Ethereum protocol ("Lido") with regard to block proposals and APMs, 
- the responsibilities Node Operators (NOs) using Lido have in performing block proposals utilizing APMs and distributing the associated rewards to stakers, as well as
- the actions that NOs can expect in case of non-conformance with this SNOP.
The standards and APM usage requirements defined herein apply to all Lido validators performing block proposal duties, including both 0x01 (legacy 32 ETH) and 0x02 (compounding / consolidated) validators, independently of effective balance size.


## B – Scope
This SNOP applies to Lido, the NOs who use any of the [Staking Router (SR)'s](https://docs.lido.fi/contracts/staking-router) existing Staking Modules (SMs) — [Curated Module v1 (CM)](https://operatorportal.lido.fi/modules/curated-module), [Curated Module v2 (CMv2)](https://operatorportal.lido.fi/modules/curated-module), [Simple Distributed Validator Technology Module (SDVTM)](https://operatorportal.lido.fi/modules/simple-dvt-module) and [Community Staking Module (CSM)](https://operatorportal.lido.fi/modules/community-staking-module) — any future SM or staking avenue, and the validators the NOs run as part of the protocol.

The following operational flows and expectations apply to all above-mentioned SMs and staking avenues, except where alternative processes or expectations are defined due to technical or operational differences.

Validators with effective balances above 32 ETH (up to 2048 ETH) may exist where the relevant Staking Module permits validator compounding or consolidation functionality. Validator consolidation operations, including transitions from 0x01 to 0x02 withdrawal credentials or balance consolidation events, do not modify proposer obligations, APM usage requirements, or reward distribution responsibilities under this SNOP. Unless explicitly defined otherwise by the relevant Staking Module documentation, consolidation does not alter the allocation of responsibilities between Lido and the NOs, and all SNOP requirements continue to apply to the resulting validator.

_NOTE: Terminology may vary in meaning depending on context. The table below aims to clarify the usage of key terms for the purposes of this SNOP and within the context of Lido._

Term|Definition|Context
:---:|---|---
Node Operator|An entity, individual, or cluster thereof that operate(s) nodes using any of Lido's SMs or staking avenues to run Ethereum validators|_CMv1, CMv2 & CSM solo operation_:<br>A single entity or individual that operates validators<br><br>_SDVTM operation_:<br>A cluster of independent entities and/or individuals that operates validators<br><br>_CSM DVT operation_:<br>An entity, individual, or cluster thereof that operates validators
Validator|A validator — also referred to as a "key" in this SNOP — is the technical component of participating in Ethereum's consensus. Each validator corresponds to a single consensus validator key and if active, it represents an effective balance ranging from 32 up to a maximum of 2048 ETH (in 1 ETH increments) which may correspond to a single 32 ETH stake or a consolidated balance under compounding withdrawal credentials. Each validator is controlled by a public-private validator signing key pair and performs duties for the network — attesting to and proposing new blocks, participating in sync committees, and reporting network violations of the slashing rules|_CMv1, CMv2 & CSM solo operation_:<br>A validator run by a single NO<br><br>_SDVTM operation_:<br>A distributed validator (DV) run by a cluster of independent NOs utilizing [distributed validator technology (DVT)](https://ethereum.org/en/staking/dvt/#distributed-validator-technology)<br><br>_CSM DVT operation_:<br>A DV run by a single NO or cluster utilizing DVT
0x01 Validator|A validator using legacy **0x01 withdrawal credentials**, typically associated with a 32 ETH effective balance and non-compounding reward behavior|Applies across CMv1, CMv2, SDVTM, and CSM where validators use legacy withdrawal credentials
0x02 Validator|A validator using **0x02 withdrawal credentials**, enabling compounding rewards and allowing the validator's effective balance to increase beyond 32 ETH (up to the protocol-defined maximum of 2048 ETH)|Applies in Staking Modules that support validator compounding or consolidation functionality
Sub-operator|A subsection of infrastructure that forms a distinct operational unit within a Node Operator and is responsible for operating a subset of that Node Operator’s validators under a defined stake weight.|Applies in CMv2


## C – Guiding Considerations
As per the [Lido DAO Vibe](https://snapshot.org/#/s:lido-snapshot.eth/proposal/0x739fbe56425d355b5e41c22bb346b7a8217afd9e84aa49863648b1c641a482e3) and regular [Guided Open Objective Setting Exercises (GOOSE)](https://snapshot.org/#/s:lido-snapshot.eth/proposal/0x58bbc5d540e46081043ef29d4d1ee56b7df4dc1b0369aa78e0c15a2403549353) performed by the community, the Lido DAO strives to contribute to the decentralization, accessibility, and censorship resistance of Ethereum. The following guiding considerations for NOs using Lido stem from these overarching goals.


Validator consolidation and compounding mechanisms may alter validator reward dynamics and proposer frequency by allowing a single validator key to represent a larger effective balance. However, such mechanisms do not alter the neutrality, censorship resistance, or fairness goals outlined in this section, and the same guiding considerations continue to apply to all validators operated as part of the Lido protocol.

### C.1 – Economic Security
From a game-theoretical perspective, economic competitiveness of the protocol is paramount in order to optimally protect Ethereum's proof-of-stake (POS) consensus from 51% attacks and to facilitate the positive impact that Lido can have on the network's validator set. The rationale for this is set out in [Hasu's maximal extractable value (MEV) proposal](https://research.lido.fi/t/proposal-optimal-mev-policy-for-lido/2489) and its adaptation to in-protocol PBS in the [Updated MEV Policy for Lido](https://research.lido.fi/t/proposal-updated-mev-policy-for-lido/12183).

Advancing this goal entails that NOs using the protocol should attempt to do so in a way that finds a suitable balance between maximizing validator rewards and optimizing duty effectiveness by performing as reliably, timely, correctly, and free of slashable offenses as possible.


Additionally, it makes sense for the Lido ecosystem to enable participants to adopt new Ethereum-aligned standards and infrastructure (following sufficient testing and security assessment) that may improve staking operation and rewards.

Since NOs set the destination address for execution layer (EL) rewards (see section [D.1](#d1--fee-recipient)), there is a possibility that NOs using Lido could try to redirect EL rewards received from the validators they operate in an attempt to earn more than the programmatically defined share of the protocol rewards. In the best interest of stakers and honest NOs, protocol mechanics make rewards stealing through the use of Lido difficult to conceal, expensive to execute, and should carry a penalty.

Regardless of whether NOs use the protocol via [permissionless bonded](https://operatorportal.lido.fi/modules/community-staking-module#block-88e6d7eca6364a758541dc1ee66a278f) or permissioned SMs, it is important that NO activities are transparently monitored to ensure fair conditions.Validator consolidation must not be used to obscure reward attribution, circumvent monitoring systems, or reduce the transparency of validator performance.  


For this purpose, a multitude of community-built open-source [tools](https://operatorportal.lido.fi/existing-operator-portal/ethereum-onboarding/no-resources-tooling) and [dashboards](https://operatorportal.lido.fi/operator-statistics-and-metrics) are publicly available.


### C.2 – Decentralization & Operational Diversity
Decentralization and operational diversity are two of the Lido DAO's core values and their continued improvement, just like that of Economic Security (see section [C.1](#c1--economic-security)), an integral premise for the robustness of the Ethereum network. For this reason, the Lido community should prioritize balancing economic security with decentralization and operational diversity to promote the health of Ethereum.

It is worth mentioning that the introduction of validator consolidation and compounding mechanisms may result in validators with higher effective balances. While such mechanisms may improve operational efficiency, mismanaged consolidation may increase stake concentration risks, as well as unintended effects on protocol decentralization, thus affecting its general resilience.

Varied validation setups — such as through geographic dispersion, infrastructure and client diversification, etc. — are critical for proactively mitigating risks of local outages, isolated bugs, and for reducing Ethereum network latency on a global scale. NOs using Lido are encouraged to contribute to these sustained efforts; historically, Lido stakers and community participants have strongly supported NOs in expanding their infrastructure to underrepresented geographic regions and in adopting diversified, multi-client setups.

Another important aspect of decentralization is [credible neutrality](https://nakamoto.com/credible-neutrality/). For Lido's NO set this generally entails openly participating in and using a variety of — potentially competing — software clients, infrastructure technologies and — in the case of APMs — mechanism or protocol implementations. Nevertheless, the principle of credible neutrality should be balanced against operational and technical security considerations, as the community sets out guidelines around what tooling can be used and how.

### C.3 – Censorship Resistance
A third attribute to balance — alongside the dimensions of Economic Security (see section [C.1](#c1--economic-security)) and Decentralization & Operational Diversity (see section [C.2](#c2--decentralization--operational-diversity)) — is censorship resistance.

Although out-of-protocol proposer-builder separation (PBS, see [Appendix A.4.1](#a41--proposer-builder-separation)) was introduced as a concept to weaken incentives that might lead to highly verticalized validator operations, its opt-in nature, the high centralization of builders, and the necessity for explicit MEV relay selection due to the implicit trust assumptions in the mechanism make it possible that Ethereum transactions can still be censored. In fact, censorship rarely takes place at the [level of the validators](https://censorship.pics/), but rather most often occurs at that of builders and (in the past) relays. In-protocol PBS (see Appendix A.4.1.4) removes the need to trust relays for protocol-guaranteed payments, but not the concentration of block building among few builders.

As outlined in decentralization and operational diversity, credible neutrality is a vital part of a healthy Ethereum and in turn is supported by participants that enable the censorship resistance of the network. As such, the design of Lido allows NOs to participate in accordance with their respective laws and regulations, while also empowering unconstrained NOs to advance and bolster the network's efforts towards censorship resistance. Similarly, given the fully on-chain and decentralized nature of the Lido protocol, stakers and the wider community can discover [the NOs’ impact on the network's censorship resistance](https://app.hex.tech/8dedcd99-17f4-49d8-944e-4857a355b90a/app/3f7d6967-3ef6-4e69-8f7b-d02d903f045b/latest?tab=all-stats#censorship-resistance).


Validators with higher effective balances created through consolidation or compounding must follow the same proposer-builder separation (PBS) and local block-building policies applicable to all Lido validators. Consolidation must not be used to bias relay or builder selection, payload sourcing, or other block-building mechanisms in ways that could weaken the censorship-resistance properties expected of Lido Node Operators.


## D – Node Operator Responsibilities
Based on the Guiding Considerations (see section [C](#c--guiding-considerations)), the following responsibilities arise for NOs using Lido with respect to the block proposal configuration of the validators they run for the protocol. This section also outlines how stakers and the community can assess NO behavior and conformance — e.g., via the [Lido Fees Monitoring Dashboard](https://fees-monitoring.lido.fi/) ("Monitoring Dashboard").

All responsibilities described in this section apply equally to validators using 0x01 (legacy) and 0x02 (compounding) withdrawal credentials. Validator consolidation or compounding events do not reset, modify, or otherwise affect a Node Operator’s compliance history under this SNOP.


### D.1 – Fee Recipient
For all validators run using Lido (including both 0x01 and 0x02 validators), the Execution Layer Rewards Vault for the [relevant Ethereum network](https://docs.lido.fi/deployed-contracts/) must be configured as the fee recipient (FR) via the appropriate setting in the validator client (VC) of choice. With in-protocol PBS, this also applies to the signed proposer preferences and to every accepted bid (see section D.5.1)

On the Monitoring Dashboard, proposed blocks marked with "Unknown FR" could indicate either a misconfiguration of an NO's infrastructure with respect to the FR, or a potential stealing attempt.

Validators with higher effective balances may propose blocks more frequently and therefore may appear more often in monitoring tools or generate higher aggregate reward inflows. Such observations alone should not be interpreted as anomalies, provided that the configured fee recipient remains the Lido EL Rewards Vault.

### D.2 – APMs Allowed List
NOs may utilize APMs that have been vetted by the community and are included in the [APMs Allowed List](https://github.com/lidofinance/documents-and-policies/blob/main/APMs%20Allowed%20List.md), maintained by the DAO-appointed [APM Committee](https://research.lido.fi/t/establishing-the-apm-committee/9998). This list consists of APMs that have been assessed as sufficiently de-risked and demonstrably beneficial to both Lido and the broader Ethereum ecosystem. Any APM seeking inclusion in the list must follow the [standard evaluation and vetting process](https://research.lido.fi/t/introducing-the-apm-framework-mechanisms-protocols-and-sidecars/9884#p-20975-validation-process-for-use-with-the-lido-protocol-4).

For each applicable validator, NOs utilizing APMs must adhere to all relevant configuration requirements, security best practices, and guidelines — including those related to the distribution of associated rewards — as defined in this SNOP, the APMs Allowed List and any referenced documentation for the relevant APM.

Where validators using 0x02 withdrawal credentials or consolidation mechanisms are supported, NOs must ensure that any utilized APM is compatible with such validators. APM implementations whose assumptions rely on 32 ETH validator balances must be revalidated accordingly. The APM Committee may require additional review of APMs as validator consolidation becomes more widely adopted within the protocol


### D.3 – Operational Best Practices
NOs using Lido and utilizing vetted APMs must generally, unless otherwise specified for a particular APM, adhere to the following principles:

Principle|Description
:---:|---
Operational Effectiveness|Manage the operation and monitoring of their validation setups to balance rewards with duty effectiveness, except where deviations are explicitly permitted to serve the objectives outlined in the Guiding Considerations (see section [C](#c--guiding-considerations)), and within the parameters defined either in this document, the APMs Allowed List (see section [D.2](#d2--apms-allowed-list)) or the usage instructions for the respective APM. Node Operators are expected to monitor any proposer performance changes resulting from validator consolidation and take appropriate operational measures if consolidation materially impacts duty effectiveness or rewards.
Fair Rewards Distribution|Distribute the lion's share of both directly associated and indirectly attributable rewards (e.g., via protocol-specific airdrops) to stakers in accordance with the allocation guidelines determined by the Lido community and facilitated by the APM Committee for each specific case. This principle applies proportionally to the total consolidated stake operated by the Node Operator. 
Responsible APM Usage|Refrain from utilizing an optional APM if its use results in a decrease of value captured or increased operational instability compared to alternative APMs, unless there are specific exceptions granted by the Lido community through the APM Committee.

### D.4 – Out-Of-Protocol PBS

Section D.4.1 applies until the activation of the Glamsterdam network upgrade on Ethereum mainnet. From that activation, section D.5 applies instead. Section D.4.2 continues to apply to builders and relays on the Builder & Relay Allowed List (see section D.5.3).

#### D.4.1 – MEV Boost Relay Allowed List [Legacy]
Unless excepted due to incompatible APM interactions, NOs must utilize out-of-protocol PBS and configure all validators run using Lido to include in the consensus client (CC) or out-of-protocol PBS sidecar (see [Appendix A.4](#a4--auxiliary-proposer-mechanisms)) of choice the address(es) of at least one vetted relay labeled as "must use some" and any number of relays marked as "may use" from the MEV Boost Relay Allowed List, without distinction on the type of validator (0x01 or 0x02) This list is available on the [Lido Node Operator Portal](https://enchanted-direction-844.notion.site/6d369eb33f664487800b0dedfe32171e?v=d255247c822c409f99c498aeb6a4e51d) or can be queried directly using the `get_relays` method of the smart contract for the [relevant Ethereum network](https://docs.lido.fi/deployed-contracts/). Any relay provider seeking inclusion in the list must follow the [standard registration process](https://research.lido.fi/t/lido-on-ethereum-call-for-relay-providers/2844) and be successfully vetted by the [Relay Maintenance Committee (RMC)](https://research.lido.fi/t/lido-on-ethereum-identify-and-constitute-relay-maintenance-committee/3386) for performance, data transparency, and operational sufficiency.

On the Monitoring Dashboard, proposed blocks marked with "Unknown PS" (payload source) and/or NOs with an abnormally high incidence of payloads sourced exclusively from "may use" relays could indicate a potential misconfiguration of an NO's infrastructure with respect to the MEV Boost Relay Allowed List.

#### D.4.2 – Troubleshooting
In case a vetted relay and/or builder experiences operational issues — e.g., incorrectly constructed payloads; delayed propagation of payload headers, response messages or unblinded payloads; unresponsive APIs — NOs should report the issue to the wider NO community and disable the affected relay(s) until service has been sufficiently and reliably restored. In case a relay does not resume nominal operation, the community and/or RMC should initiate communication regarding the issue and effectuate the removal of the faulty relay from the MEV Boost Relay Allowed List.

### D.5 – In-Protocol PBS
From the activation of the Glamsterdam network upgrade on Ethereum mainnet, this section applies to all validators run using Lido in place of section [D.4.1](#d41--mev-boost-relay-allowed-list). In-protocol PBS (ePBS, see [Appendix A.4.1.4](#a414--in-protocol-pbs-epbs)) allows a single bid to carry two types of payment to the proposer: a trustless payment (`value`), guaranteed by the Ethereum protocol once the proposer includes the bid, and a trusted payment (`execution_payment`), settled outside the protocol and therefore subject to counterparty risk.
 
NOs are expected to source blocks for validators run using Lido competitively, maximizing the rewards attributable to the protocol without preferential treatment of particular builders, including builders affiliated with the NO, subject to legitimate operational and reliability constraints. To this end, bids are sourced through two tracks. Both apply regardless of how a bid arrives: over the peer-to-peer (p2p) bidpool, through a direct Builder API connection, or through a sidecar on the APMs Allowed List (see section [D.2](#d2--apms-allowed-list)).
 
| | Trustless track | Trusted track |
| --- | --- | --- |
| Payment | Protocol-guaranteed payments only (`execution_payment = 0`) | Bids containing a trusted payment (`execution_payment > 0`) |
| Transport | p2p bidpool, direct Builder API connection, or sidecar | Direct Builder API connection or sidecar |
| Eligible builders | Any builder meeting Ethereum's in-protocol requirements (see section [D.5.2](#d52--trustless-track)) | Builders and relays on the Builder & Relay Allowed List (see section [D.5.3](#d53--trusted-track)) |
| Configuration | p2p: whole-key settings in the VC<br>Direct connection or sidecar: per-entry settings with `max_execution_payment = 0` | Per-entry settings with `max_execution_payment > 0` |
| Governance | No Lido approval required | Allowed List maintained by the DAO and vetted by the CMC |
 
#### D.5.1 – Proposer Preferences & Fee Recipient
 
For all validators run using Lido, NOs must:
 
- broadcast signed proposer preferences for each upcoming proposal slot, naming the Lido EL Rewards Vault (see section [D.1](#d1--fee-recipient)) as fee recipient; and
- only accept bids that name the EL Rewards Vault as fee recipient. Both trustless and trusted payments must be delivered to the EL Rewards Vault.
 
A validator that broadcasts no proposer preferences for a slot accepts no trustless bids for that slot.
 
#### D.5.2 – Trustless Track
 
- NOs must keep p2p bid reception enabled on every node capable of proposing blocks for validators run using Lido.
- Whole-key settings in the VC must not exclude p2p bids, except through a min-bid within the limits set in section [D.6](#d6--local-block-building).
- NOs may also source trustless bids through direct Builder API connections or sidecars, including from builders not on the Builder & Relay Allowed List, provided those entries are limited to trustless bids (`max_execution_payment = 0`). NOs are responsible for confirming that builders they configure this way are registered in-protocol.
- No approval from Lido is required for builders on this track. Any builder meeting Ethereum's in-protocol requirements can win a Lido slot through this track:
    - registration of a BLS public key through the builder deposit contract;
    - a deposit of at least 1 ETH, with the deposit epoch finalized;
    - bids signed with the registered builder key;
    - sufficient available balance to cover the in-protocol payment; and
    - a valid bid, meeting slot, parent, gas limit and other protocol requirements.
 
#### D.5.3 – Trusted Track
 
Builders and relays offering payments outside Ethereum's protocol guarantees must be approved through the Builder & Relay Allowed List, the successor to the MEV Boost Relay Allowed List (see section [D.4.1](#d41--mev-boost-relay-allowed-list)), maintained by the DAO and vetted by the [Curated Module Committee (CMC)](https://research.lido.fi/t/proposal-transition-the-lnosg-into-the-cmc/11341).
 
- NOs may only enable trusted payments (`max_execution_payment > 0`) on entries for builders and relays on the Builder & Relay Allowed List.
- NOs must configure at least one, and as many as possible, of the entries labeled "must use some", and any number of entries labeled "may use".
- Relays running an open auction remain the preferred entry type. Direct builder connections may also be approved, subject to an assessment of their reliability, transparency and payment practices.
 
Entries on the MEV Boost Relay Allowed List remain eligible after the activation of in-protocol PBS if they:
 
1. are registered as an in-protocol builder, or relay only for registered builders;
2. have published the builder public keys and indices they bid with, and keep them current;
3. ran an ePBS-compatible Builder API endpoint on the Hoodi testnet through the Glamsterdam fork; and
4. keep public bid and delivered-payload data that Lido monitoring can consume.
 
New applicants, including individual builders, must follow the [standard registration process](https://research.lido.fi/t/lido-on-ethereum-call-for-relay-providers/2844) and be vetted by the CMC before being added to the list.
 
#### D.5.4 – Configuration Consistency
 
Every node that could serve a proposal for validators run using Lido, including backup and failover nodes, must conform to this section. DVT clusters must apply the same configuration across all cluster members, subject to their middleware's ePBS support.
 
#### D.5.5 – Builder Failures
 
Clients are developing safeguards, such as circuit breakers and builder-specific blacklisting, that stop requesting bids from builders that fail to reveal a committed payload. These safeguards are client-specific and still changing. Where available, NOs should keep them enabled and report incidents through the process in section [D.4.2](#d42--troubleshooting).
 
A builder or relay on the Builder & Relay Allowed List that fails to reveal a committed payload, or to deliver a trusted payment in full, is handled under section D.4.2 and [Appendix A.4.1.3](#a413--builder--relay-operator-responsibilities--incident-management).
 

### D.6 – Local Block Building
NOs may configure validators run using Lido to enable local block building (see [Appendix A.3](#a3--local-block-building)) in order to improve the network's censorship resistance and reduce reliance on relays, if the incremental value of proposed blocks with externally-sourced payloads is low and the parameterization generally falls within permitted limits. Given the evolving technical options and volatile market conditions of Ethereum, the permitted methods and values for local block building are defined by social consensus among NOs, DAO contributors, and the wider staking community in the [Lido Node Operator MEV Boost min-bid guidance thread](https://research.lido.fi/t/lido-node-operator-mev-boost-min-bid-guidance/3347) on the [Lido Research Forum](https://research.lido.fi/).

With in-protocol PBS (see section D.5), the min-bid values set out in the above-mentioned thread apply both to the whole-key settings that govern p2p bids and to each configured builder or relay entry. The current guidance continues to apply at the activation of in-protocol PBS, and will be reviewed once sufficient mainnet data is available. NOs must not deliberately bypass competitive builder bids or favor locally built blocks where higher-value eligible bids are available.

NOs opting into local block building must adhere to all relevant configuration requirements defined in this SNOP, the APMs Allowed List (see section [D.2](#d2--apms-allowed-list)) and the above-mentioned thread.

On the Monitoring Dashboard, proposed blocks marked with "Unknown PS" may indicate a potential misconfiguration of an NO's infrastructure with respect to local block building.

## E – Consequences of Non-Conformance
When potential NO non-conformance with Lido protocol rules and expectations is observed, the below actions will be taken. The actions and follow-up procedures may differ depending on the SM or staking avenue. For example, while NOs are identifiable in the permissioned CM and SDVTM, NOs within the permissionless CSM may remain anonymous, thus reaching out to the latter is only possible if they have voluntarily shared contact information with the community. Furthermore, bonded SMs, like CMv2 and the CSM, allow additional options for automated conformance mechanisms compared to bondless SMs such as the CM and SDVTM.

The table below outlines the consequences for non-conformance with the Node Operator Responsibilities (see section [D](#d--node-operator-responsibilities)) in regard to block proposals using Lido, along with the SM to which each action applies.

| Action | CM/CMv2 | SDVTM | CSM |
| --- | --- | --- | --- |
| If a proposed block with an unknown FR, or a signed proposer preference or accepted bid naming a fee recipient other than the Lido Execution Layer Rewards Vault (see section [D.5.1](#d51--proposer-preferences--fee-recipient)), is detected, contributors to the Lido Node Operator Mechanisms (NOM) workstream reach out to the NO and request a clarification. If a force majeure event can be ruled out as the cause of the incident and no reasonable explanation is provided, it must be assumed that the FR has been misconfigured and/or the block rewards have been stolen.<br><br>Depending on the severity of the case, community members may consider to raise a formal issue with the NO on the Lido Research Forum, request remediative action, propose the transfer of any missing rewards to the Lido Execution Layer Rewards Vault (see section [D.1](#d1--fee-recipient)), or other actions, including the offboarding of the NO. In the case of CMv2, the [CMC](https://research.lido.fi/t/proposal-transition-the-lnosg-into-the-cmc/11341) may additionally apply a penalty via the General Delayed Penalty mechanism. | | ✔️ | ✔️ |
| If a proposed block with an unknown FR is detected, an amount of the affected NO's bond equal to the respective block rewards plus an additional 0.1 ETH disincentive is algorithmically locked for 8 weeks. During this period, the NO is afforded to discuss the situation in the [CSM Support category](https://research.lido.fi/c/csm-support/21) of the Lido Research Forum.<br><br>Once the NO compensates Lido for the incident or upon expiry of the challenge period — if it is determined that the issue was caused by a force majeure event — the lock is lifted. However, if neither a reasonable explanation is provided, nor compensation transferred to the Lido Execution Layer Rewards Vault (see section [D.1](#d1--fee-recipient)), the [CSM Committee](https://research.lido.fi/t/community-staking-module-committee/8333) initiates an [Easy Track motion](https://lido.fi/governance#easy-track) to propose to the Lido DAO to burn the locked portion of the NO's bond as a penalty.<br><br>If any of the NO's validators are unable to provide a full bond — i.e. become unbonded — as a result of the enforcement, those validators are [requested to exit the protocol](https://lido.mypinata.cloud/ipfs/QmZTMfmJZsYHz61f2FjhYdh5VNu6ifjYQJzYUGkysHs8Uu). | ❌ | ❌ | ✔️ |
| If unintended proposal behavior — e.g., due to suboptimal operational practices (see section [D.3](#d3--operational-best-practices)) or inconsistent configuration across nodes (see section [D.5.4](#d54--configuration-consistency)) — is detected, contributors to the NOM workstream (in case of the CSM, to the CSM Committee; and in the case of the CMv2, to the CM Committee) reach out to the NO and request a clarification. If a force majeure event can be ruled out as the cause of the incident and no reasonable explanation is provided, it must be assumed that the validation setup was neglectfully managed.<br><br>Depending on the severity of the case, community members may consider to raise a formal issue with the NO on the Lido Research Forum, request remediative action, propose the transfer of any potentially missing rewards to the Lido Execution Layer Rewards Vault (see section [D.1](#d1--fee-recipient)), or other actions, including the offboarding of the NO. In these cases, the CMC may also apply a penalty via General Delayed Penalty mechanism for CMv2 validators. Moreover, the protocol has [extrordinary powers](https://research.lido.fi/t/triggerable-withdrawals-framework-in-the-lido-protocol/10299) to request Execution Layer exits from Node Operators when affected validators are unresponsive to exit requests. | ✔️ | ✔️ | If the NO is identifiable |
| Prior to the activation of in-protocol PBS (see section [D.4](#d4--out-of-protocol-pbs)), if an unknown PS and/or NO with an abnormally high incidence of proposed blocks with payloads sourced exclusively from "may use" relays is detected, contributors to the NOM workstream (or in case of the CSM, to the CSM Committee) reach out to the NO and request a clarification. If a force majeure event can be ruled out as the cause of the incident and no reasonable explanation is provided, it must be assumed that an unvetted relay has been configured and/or the "must use some" selection ignored.<br><br>Depending on the severity of the case, community members may consider to raise a formal issue with the NO on the Lido Research Forum, request remediative action, propose the transfer of any potentially missing rewards to the Lido Execution Layer Rewards Vault (see section [D.1](#d1--fee-recipient)), or other actions, including the offboarding of the NO. In these cases, the CMC may also apply a penalty via General Delayed Penalty mechanism for CMv2 validators.<br><br>*NOTE: Automated enforcements to these kind of non-conformances are currently under development for [CSM v2](https://snapshot.box/#/s:lido-snapshot.eth/proposal/0xf7b718e7807f763ba826735781145dd06b79b0228b37b74a22dd5ac252e03c40).* | ✔️ | ✔️ | If the NO is identifiable |
| From the activation of in-protocol PBS (see section [D.5](#d5--in-protocol-pbs)), if missing proposer preferences or evidence of disabled p2p bid reception, a bid containing a trusted payment accepted from a builder not on the Builder & Relay Allowed List, a locally built block proposed while eligible external bids above the applicable min-bid were observed, or a selected bid below the bid-value deviation threshold (see section [D.5.6](#d56--monitoring)) is detected, contributors to the NOM workstream (in case of the CSM, to the CSM Committee; and in the case of the CMv2, to the CM Committee) reach out to the NO and request a clarification. If a force majeure event can be ruled out as the cause of the incident and no reasonable explanation is provided, it must be assumed that p2p bid reception has been disabled, trusted payments have been enabled for an unvetted builder, and/or eligible external bids have been bypassed.<br><br>Depending on the severity of the case, community members may consider to raise a formal issue with the NO on the Lido Research Forum, request remediative action, propose the transfer of any potentially missing rewards to the Lido Execution Layer Rewards Vault (see section [D.1](#d1--fee-recipient)), or other actions, including the offboarding of the NO. In these cases, the CMC may also apply a penalty via General Delayed Penalty mechanism for CMv2 validators. | ✔️ | ✔️ | If the NO is identifiable |

# Appendix

## Appendix A – Ethereum Standards, Auxiliary Proposer Mechanisms & Infrastructure

### A.1 – Advancing Ethereum's State
Advancing Ethereum's state revolves around appending new blocks to the blockchain and begins with the POS consensus mechanism pseudo-randomly allocating the block proposal duty for an upcoming slot to one of the active validators. Once the allocated slot arrives, the validator compiles relevant [consensus layer (CL) and EL data](https://ethereum.org/en/developers/docs/blocks/#block-anatomy) into a block, signs, and broadcasts it to the network. The other validators then check the proposed block for validity and issue attestations voting for the chain they view as canonical. If the proposed block receives the heaviest attestation weight, it is selected as the chain head according to the [fork choice rule](https://eth2book.info/capella/part2/consensus/lmd_ghost/). The block can then be [finalized](https://eth2book.info/capella/part2/consensus/casper_ffg/) when two-thirds of the validator stake has attested to it and its descendants, thus ultimately updating the global state of Ethereum.

Sometimes a validator fails to populate a block with information beyond the minimum structure and header required for validity, or to propose an otherwise valid block to the network altogether. These so-called "empty blocks" and "missed slots" lead to the Ethereum state remaining unchanged.

Another exceptional case is a block that is temporarily part of the canonical chain, but replaced by another block before finalization through events such as reorganizations ("reorgs") and "forks" of Ethereum's [Gasper consensus mechanism](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/gasper/). This can happen, e.g., because the block was proposed to the network too late to reach and obtain the attestations of a sufficient number of validators, because the blockchain split due to changes in (or differing interpretations of) protocol rules, or via changes to the state or rules enforced via social consensus (a user-activated "soft fork"). A block that is abandoned before it becomes finalized is called an "orphan".

### A.2 – Beacon Node APIs
The [Beacon Node APIs](https://ethereum.github.io/beacon-APIs) are exposed by beacon nodes (BNs) enabling the CC or VC to query and participate in the Beacon Chain (BC) according to [Ethereum's consensus specification](https://github.com/ethereum/consensus-specs) as implemented by the different clients. The Beacon Node APIs are relevant to this SNOP both as the standard implemented enabling nodes to perform fundamental validator duties but also as the broader mechanism through which some APMs integrate into and augment the block proposal process — usually via the Builder API, which is technically separate and also entails connection with the EL (see [Appendix A.4.1.2](#a412--builder-api)).

### A.3 – Local Block Building
In local block building, the validator allocated to the proposal duty of a slot packs the transactions to be included in the block into an [execution payload](https://eth2book.info/capella/part3/containers/execution/#executionpayload) up to the block's [gas limit](https://ethereum.org/en/developers/docs/gas/#block-size) through the use of the attached execution client (EC). The transactions can originate from the NO of the validator itself, from users who sent them to the NO via some side-channel mechanism for inclusion, and most likely and predominantly from Ethereum's public mempool through the EL gossip network. A block built with a locally-constructed payload is sometimes referred to as "vanilla".

### A.4 – Auxiliary Proposer Mechanisms
APMs offer a structured framework for evaluating and understanding the role of mechanisms, protocols, and sidecars that work alongside Ethereum validators within its evolving consensus environment. Together, the three main components of the [APM Framework](https://research.lido.fi/t/introducing-the-apm-framework-mechanisms-protocols-and-sidecars/9884) enable enhanced functionality compared to the default block proposal process:

- Mechanisms define an objective and a method to achieve it within the Ethereum block proposal process. They establish the fundamental logic guiding proposer behavior — e.g., the PBS mechanism.
- Protocols are structured specifications for the standards, rules, and configurations of a given mechanism. They can exist in-protocol, out-of-protocol, or as hybrids (within the Ethereum ecosystem), shaping how mechanisms operate in practice — e.g., MEV-Boost as an out-of-protocol specification for the PBS mechanism.
- Sidecars are services or software components that support protocols, acting alongside validator software to enable their functionality — e.g., MEV-Boost as a client-side software to participate in the MEV-Boost protocol.

Protocols may also introduce additional clients or require modifications to existing node software. While these aren't strictly classified as sidecars, they function similarly within the APM Framework. Examples include [mev-geth](https://github.com/flashbots/mev-geth) and the MEV-Boost Relay client.

A single mechanism can be implemented by multiple protocols, which in turn may rely on various sidecars. This generally follows a 1:n:n relationship — one mechanism can have multiple implementations in the form of protocols; and each protocol can be enabled by multiple sidecars. In some cases, a sidecar may even support multiple protocols.

In order to assess security, operational robustness, and value chain impact, APMs undergo a structured vetting process by the APM Committee before adoption. This process aids in the mitigation of risks, assesses benefits, and sets protocol standards for their integration into Lido's NO set.

As the field of APMs is a rapidly changing landscape of software offerings and implementations, the APMs Allowed List (see section [D.2](#d2--apms-allowed-list)) is maintained by the APM Committee as a separate document in the Lido GitHub repository so that it may be revised and updated timely.

#### A.4.1 – Proposer-Builder Separation
 
[PBS](https://notes.ethereum.org/@vbuterin/pbs_censorship_resistance) is a mechanism designated to address the increasing complexity of the block proposal process and concerns around increasing centralization of the stack by sophisticated actors. PBS resolves this by separating two aspects of the proposal process: the construction of the payload and the proposal of the block and its contents (including the payload). The separation of roles reduces the complexity for the proposer, who — in contrast to local block building (see [Appendix A.3](#a3--local-block-building)) — only has to select from payloads constructed and propagated by specialized third-party builders who compete in an auction, wrap that payload in a block, and propose it to the network. This allows operators who have more limited resources (e.g., weaker hardware) to fulfill block proposal duties and actively contribute to the security of the network, while still being competitive with proposers who have more resources at their disposal.
 
##### A.4.1.1 – Out-Of-Protocol PBS & MEV-Boost
 
In the case of PBS, although a concept discussed since before The Merge, no in-protocol version was implemented into the core protocol until the Glamsterdam network upgrade, which introduces in-protocol PBS through [EIP-7732: Enshrined Proposer-Builder Separation (ePBS)](https://eips.ethereum.org/EIPS/eip-7732) (see [Appendix A.4.1.4](#a414--in-protocol-pbs-epbs)). Until then, the de facto standard for out-of-protocol PBS is [MEV-Boost](https://boost.flashbots.net/), which is [Flashbots' reference design proposal](https://ethresear.ch/t/mev-boost-merge-ready-flashbots-architecture/11177) for a [PBS-friendly MEV marketplace](https://ethresear.ch/t/proposer-block-builder-separation-friendly-fee-market-designs/9725), whose architecture also served as basis for the specification of Ethereum's own Builder API (see [Appendix A.4.1.2](#a412--builder-api)). Consequently, the combination of Builder API and MEV-Boost — the protocol, corresponding relay client and BN sidecar — is the [most widely used implementation](https://mevboost.pics/) of out-of-protocol PBS today.
 
MEV-Boost has also addressed concerns about a weakness of PBS in protecting Ethereum's censorship resistance that had already been expressed for in-protocol variants. The [minimum bid value ("min-bid")](https://www.flashbots.net/#9f18e7f297d6443c895d870df3ee5d2a) allows proposers to forego a limited amount of EL rewards and — instead of sourcing externally-constructed payloads for slots where the highest builder bid is below the min-bid configured by the proposer — generate payloads locally (see [Appendix A.3](#a3--local-block-building)), which increases the likelihood of inclusion for transactions which otherwise may be left out by the third-party builders for reasons other than their pure value.
 
##### A.4.1.2 – Builder API
 
[Ethereum's temporary out-of-protocol PBS solution](https://ethereum.github.io/builder-specs/), for validators to delegate the payload construction duty of allocated slots to external builders. The Builder API has been designed to establish a direct one-to-one connection between a proposer and a builder, as configured in the proposer's CC. The MEV-Boost protocol and relevant out-of-protocol PBS sidecar implementations extend this functionality by interfacing with the Builder API in a multiplexer-like fashion allowing the proposer to connect to a multitude of builders (through relays).
 
With in-protocol PBS (see [Appendix A.4.1.4](#a414--in-protocol-pbs-epbs)), the Builder API is updated for the Gloas fork. The VC lists the builders and relays to request bids from, the BN requests bids from them alongside the bids it receives over the p2p bidpool, and sidecars such as Commit-Boost may continue to aggregate several builder and relay connections. Bids served over the Builder API may include a trusted payment in addition to the trustless payment.
 
##### A.4.1.3 – Builder & Relay Operator Responsibilities & Incident Management
 
Given the trusted nature of out-of-protocol PBS, it behooves builder and relay operators to ensure that they and the infrastructure they operate function effectively, performantly, and efficiently, and that any and all communications are made timely and professionally.
 
With in-protocol PBS, builder and relay operators on the Builder & Relay Allowed List (see section [D.5.3](#d53--trusted-track)) are additionally expected to remain registered as in-protocol builders (or relay only for registered builders), publish and keep current the builder public keys and indices they bid with, keep public bid and delivered-payload data that Lido monitoring can consume, and reveal committed payloads and deliver trusted payments in full. A failure to reveal a committed payload or to deliver a trusted payment is treated as an incident under this section.
 
Builder and relay operators should notify relevant Lido stakeholders — e.g., NOs and the NOM workstream — as soon as possible upon identification of an issue with any of the infrastructure that they operate. Notification may be performed through public (e.g., the Lido Research Forum or Discord) and/or private channels (e.g., Telegram group chats) so that NOs can proceed with appropriate changes to their configurations.
 
During an incident, builder and relay operators should provide regular updates with regard to the status. Following the conclusion, the operators should provide a report or post-mortem that details at minimum the root cause, fixes performed, if/how soon the infrastructure will be back in service, and what steps have been undertaken to prevent the likelihood of similar incidents in the future. Additionally, in cases where block production was adversely affected (see section [D.4.2](#d42--troubleshooting)), the operators should advise as to what steps will be taken — if any — to reimburse validators for any missed, invalid, etc. blocks and/or inaccurate bids.
 
Incidents will be reviewed on an ad-hoc basis by the NO and Lido communities. These reviews will inform DAO governance decisions regarding whether relay operators and the relays that they operate will continue to be considered vetted and ratified for use by NOs or not.
 
Relay operators which exhibit poor or otherwise unacceptable communication and especially performance of their relays — such as, but not limited to, inability to performantly and timely register validators or propagate bids and payloads, not verify bids, not simulate payload validity, etc. — and/or fail to conform with the expectations outlined above with regard to incident management, will be subject to removal from the MEV Boost Relay Allowed List (see section [D.4.1](#d41--mev-boost-relay-allowed-list)) or the Builder & Relay Allowed List (see section [D.5.3](#d53--trusted-track)).
 
##### A.4.1.4 – In-Protocol PBS (ePBS)
 
[EIP-7732: Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732), introduced with the Glamsterdam network upgrade, brings PBS into Ethereum's consensus protocol. Its main elements are:
 
- **Builders as in-protocol entities.** Builders register a BLS public key through the builder deposit contract, with a deposit of at least 1 ETH. They are not subject to the validator deposit and exit queues, and their balance backs the payments they commit to.
- **Two types of payment.** A bid commits to an execution payload by its block hash and can include a trustless payment (`value`) and a trusted payment (`execution_payment`). The trustless payment is deducted from the builder's balance and owed to the proposer once the bid is included in a beacon block, whether or not the builder reveals the payload. The trusted payment is settled outside the protocol, typically within the payload, so it is only received if the builder delivers.
- **Split block flow.** The proposer commits to a bid in its beacon block, and the builder then reveals the payload. A subset of validators, the Payload Timeliness Committee (PTC), attests to whether the payload was revealed in time.
- **Bid transport.** Builders can broadcast bids over the p2p bidpool, which only carries trustless bids, or serve them over a direct Builder API connection (see [Appendix A.4.1.2](#a412--builder-api)), which can carry both payment types.
- **Proposer preferences.** Validators broadcast signed preferences for upcoming proposal slots, specifying the fee recipient and gas limit. Builders use them to construct bids, and the trustless payment is paid to the fee recipient named in the bid. A validator that broadcasts no preferences for a slot accepts no trustless bids for that slot.
- **Client configuration.** Bid handling moves into the BN and is configured in the VC. Whole-key settings (`min_bid`, `builder_boost_factor`) apply to p2p bids, and each direct or sidecar entry has its own URL, builder public keys, `min_bid`, `builder_boost_factor` and trusted payment cap (`max_execution_payment`). When comparing bids, clients count a bid's trusted payment only up to the cap of the entry it arrived through. With a cap of zero, only the trustless payment counts.
- **Attribution.** Every bid is signed by a registered builder, and self-built blocks are identifiable, so the payload source of every block can be attributed.
 
Local block building (see [Appendix A.3](#a3--local-block-building)) and min-bid remain available under ePBS. See also the [Gloas honest validator specification](https://ethereum.github.io/consensus-specs/specs/gloas/validator).
