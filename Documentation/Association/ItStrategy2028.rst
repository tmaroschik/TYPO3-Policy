:navigation-title: IT Strategy 2028
..  include:: /Includes.rst.txt
..  _t3a-it-strategy-2028:

===================================
TYPO3 Association IT Strategy 2028
===================================

:Document Owner: `Thomas Maroschik <https://my.typo3.org/u/tmaroschik>`__
:Version: 1.0, adopted by the TYPO3 Association Board on 9 December 2026

This strategy balances highly available global services with protecting volunteers from operational burnout. It outlines the technical, financial, and operational framework for the TYPO3 Association's infrastructure and tooling.

..  _t3a-it-strategy-2028-principles:

Guiding Principles
==================

Volunteer bandwidth is our most critical resource. Volunteers provide domain expertise for application configuration, upgrades, and community enablement. They are not expected to act as 24/7 on-call firefighters or sysadmins for commodity services or public production origins.

Infrastructure must be standardized, predictable, low maintenance, and fully documented using Infrastructure as Code (IaC).

Tooling and infrastructure must provide equitable, high-performance access for contributors worldwide. System speed, availability, and project memory must avoid regional bias toward the DACH region and must not penalize contributors based on location or time zone.

Digital sovereignty is defined by open-source software and open standards, data ownership within European or Swiss jurisdictions, control of the identity layer, and the ability to switch providers freely. It does not require owning physical hardware or operating every service in-house.

..  _t3a-it-strategy-2028-operating-model:

Operating Model
===============

To protect volunteer bandwidth, we divide our services into three categories running on one shared foundation:

+------------------+------------------+------------------+------------------+
| Category         | Definition       | Hosting strategy | Volunteer role   |
+==================+==================+==================+==================+
| Commodity IT     | Email, document  | Fully managed    | Zero             |
|                  | sync, video      | SaaS using       | infrastructure   |
|                  | conferencing,    | non-profit free  | burden.          |
|                  | team chat.       | tiers where      |                  |
|                  |                  | possible.        |                  |
+------------------+------------------+------------------+------------------+
| Public Platforms | Production       | Managed hosting  | Application and  |
|                  | services the     | or a contracted  | content owners.  |
|                  | TYPO3 ecosystem  | operator for the | No origin        |
|                  | consumes:        | runtime. The     | administration   |
|                  | typo3.org,       | Association owns | or on-call duty. |
|                  | typo3.com,       | the domain, the  |                  |
|                  | extensions.typo3 | application, and |                  |
|                  | .org, and other  | the data.        |                  |
|                  | public TYPO3 web |                  |                  |
|                  | properties.      |                  |                  |
+------------------+------------------+------------------+------------------+
| Core IP          | Gerrit, GitLab,  | Self-hosted or   | Application      |
|                  | YouTrack,        | dedicated cloud. | experts          |
|                  | Bugsink, and     |                  | handling L2/L3   |
|                  | TYPO3-specific   |                  | configuration    |
|                  | contributor      |                  | and updates.     |
|                  | tools.           |                  |                  |
+------------------+------------------+------------------+------------------+
| Shared           | Domain           | IaC-managed,     | Architecture and |
| Foundation       | registration,    | operated under   | review. No       |
|                  | DNS, TLS         | the highest SLA  | manual           |
|                  | certificates,    | and 24/7 NOC     | operation.       |
|                  | central identity | model.           |                  |
|                  | (Keycloak), CDN, |                  |                  |
|                  | compute,         |                  |                  |
|                  | backups,         |                  |                  |
|                  | monitoring,      |                  |                  |
|                  | transactional    |                  |                  |
|                  | email, and       |                  |                  |
|                  | deployment       |                  |                  |
|                  | pipelines used   |                  |                  |
|                  | by Public        |                  |                  |
|                  | Platforms, Core  |                  |                  |
|                  | IP, and          |                  |                  |
|                  | downstream SaaS. |                  |                  |
+------------------+------------------+------------------+------------------+

We buy utilities, pay to operate public platforms, and spend volunteer effort only where the knowledge is TYPO3-specific and cannot be contracted. We do not use volunteer effort to maintain utilities like email servers or keep public production origins online. Public Platforms, Core IP, and the Shared Foundation prioritize open-source software and hosting under European or Swiss jurisdiction. For Commodity IT, we make a deliberate trade-off: we use managed third-party SaaS to protect volunteer bandwidth and the IT budget, and we limit vendor dependency through central identity control and independent data exports.

Public Platforms are a separate class because they are not replaceable by generic SaaS. Their outages are public, affect every TYPO3 user and integrator, and carry reputational risk, so they cannot depend on volunteer availability the way Core IP configuration work can. Many of them run on TYPO3 itself and demonstrate the product, making their stability both a brand matter and an IT matter. Contracted operators keep the underlying runtime online 24/7, while volunteers guide regular application development. When urgent TYPO3 CMS upgrades or application-level security patches cannot wait for volunteer availability, TYPO3 GmbH staff carry them out during business hours.

Every new or existing service is assigned to exactly one category before procurement or deployment. If a service does not clearly fit, it is classified by its audience and impact: public-facing and ecosystem-critical services are Public Platforms; contributor-facing TYPO3-specific tooling is Core IP; everything else is Commodity IT.

..  _t3a-it-strategy-2028-sla:

Service Level Agreements (SLAs) and Incident Response
=====================================================

Stable services let contributors participate at any hour.

Public Platforms carry the highest availability targets because their outages are visible to the entire ecosystem. Core IP and the Shared Foundation follow, sized to contributor impact. Commodity IT relies on the SLA of its SaaS provider.

Where volunteers cannot guarantee 24/7 monitoring, paid external Network Operations Center (NOC) services provide L1 runtime SLAs. Public Platforms and the Shared Foundation are always covered by the NOC or the contracted operator. Target Recovery Point Objectives (RPO) and Recovery Time Objectives (RTO) are defined per category, with Public Platforms and Shared Foundation prioritizing minimal data loss (RPO < 1 hour) and rapid restoration (RTO < 4 hours). Clear incident escalation pathways dictate when L1 NOC operators transition unresolved incidents to L2/L3 volunteer application experts or vendor support.

All critical self-hosted and operator-run services must have clear runbooks. The external NOC or operator executes these runbooks, such as expanding a disk or restarting a service, to mitigate outages without waking up the volunteer team.

If a high SLA cannot be guaranteed internally or via a NOC overlay for a critical tool, the service will migrate to a paid external managed service or SaaS.

..  _t3a-it-strategy-2028-identity:

Sovereign Identity
==================

We retain control over access and contributor identities by owning the security perimeter, even when using third-party SaaS.

A self-hosted, open-source identity provider, such as Keycloak, acts as the master gateway for all systems, including administrative and editorial access to Public Platforms. Using open-source software here avoids vendor lock-in at the identity layer.

Services like Google Workspace or Slack act only as downstream service providers via SAML/SSO. They hold no keys and do not manage the contributor database. Offboarding a contributor in the identity provider instantly severs their access across all platforms globally. To ensure business continuity during identity provider outages, robust disaster recovery procedures include secondary identity mirrors and emergency administrative access protocols.

Contracted operators of Public Platforms and the Shared Foundation receive access through the same identity provider. Their access is scoped, logged, and revocable by the Association at any time. The Association regularly reviews privileged access for volunteers and contracted operators and removes permissions that are no longer needed.

Domains are the foundation of the TYPO3 brand and of every service in this strategy. All Association domains will move to a registrar account that the Association maintains itself, such as INWX or CentralNic. The Association is the registered holder of every domain, access to the registrar account is restricted to named Association roles with at least two authorized holders, and registry lock is used for critical domains where the registry supports it. Hosters, operators, and agencies manage DNS records only, never domain ownership.

..  _t3a-it-strategy-2028-global-reach:

Global Reach and Performance Equity
===================================

The TYPO3 Association serves a worldwide community. Our architecture and tooling must ensure equivalent performance and equitable participation across all geographies.

Infrastructure for Public Platforms and contributor tools is deployed and cached edge-first to guarantee equal responsiveness for users, contributors, and automated systems globally. Global caching layers and edge distribution eliminate latency penalties outside primary regions and remove regional hosting bias. This distribution also absorbs traffic spikes during major releases and announcements. Advanced edge-level bot protection, rate limiting, and DDoS mitigation protect public origin infrastructure from automated disruption without sacrificing global user performance.

Tooling selection prioritizes asynchronous workflows, transparent decision-making, and searchable project history so that contributors in any time zone can participate equally without requiring real-time presence.

..  _t3a-it-strategy-2028-financial:

Financial and Procurement Strategy
==================================

The IT budget must be used efficiently, focusing on the return on investment of every decision and its impact on annual recurring costs.

We actively seek and use free SaaS offerings, cloud credits, and non-profit tiers like “Google Workspace for Nonprofits” to minimize recurring costs.

Money saved on raw infrastructure, such as migrating to more cost-effective cloud providers like Hetzner, and on commodity SaaS will be reallocated toward securing L1 NOC services, operating Public Platforms, and enabling community contributions.

The IT budget is planned and reported per category (Commodity IT, Public Platforms, Core IP, Shared Foundation). This allows the Board to see where recurring costs sit and where volunteer effort is being replaced by paid operation.

Procurement of NOC and platform operators follows transparent selection criteria and conflict-of-interest rules whenever sponsors, members or agencies bid on contracts.

..  _t3a-it-strategy-2028-exit-strategy:

Vendor Mobility and Exit Strategy
=================================

The Association must be able to leave a vendor at any time.

We enforce continuous or scheduled data exports from primary SaaS providers to independent cold storage. All critical backups employ immutable storage (WORM) policies and cryptographic verification to prevent tampering or loss from ransomware attacks.

Data for Public Platforms, Core IP, and the Shared Foundation is backed up to storage that is independent of the hosting provider and the contracted operator. Regular restore tests from cold storage verify that backups and SaaS exports can be recovered cleanly.

Public Platforms and the Shared Foundation are defined in IaC owned by the Association so that a hosting provider or operator can be replaced without rebuilding the services from scratch.

Once a year, the ecosystem unit conducts a migration drill, such as practicing a transition from Google Workspace to Nextcloud or moving a Public Platform to a different hosting provider. This proves the Association is not permanently locked into its current SaaS providers, hosters, or operators. A formal exit readiness audit is performed annually to evaluate vendor lock-in risks, data portability compliance, and migration documentation.

..  _t3a-it-strategy-2028-security:

Security, Supply Chain, and Compliance
======================================

TYPO3 infrastructure builds, signs, and distributes software consumed by tens of thousands of production installations worldwide. Protecting the software supply chain carries the same priority as keeping services online.

Cryptographic keys used to sign TYPO3 releases, Composer metadata, and packages distributed through get.typo3.org and extensions.typo3.org are held in hardware-backed or isolated key management systems and excluded from general CI variables and personal devices. Continuous integration pipelines execute untrusted community patch builds inside ephemeral, isolated runner environments with no network or credential path to production origins or release secrets.

Security incidents are distinct from operational outages. When monitoring or community reports indicate a suspected breach or supply-chain compromise, standard NOC restart runbooks pause and handling transfers to the TYPO3 Security Team and infrastructure leads. Response procedures revoke affected sessions in the identity provider, preserve forensic evidence before hosts are rebuilt from IaC, and coordinate public disclosure.

Infrastructure and contributor tooling support the Association's legal obligations as an Open-Source Software Steward under the EU Cyber Resilience Act (CRA). Build pipelines and issue trackers provide documented vulnerability handling workflows, automated Software Bill of Materials (SBOM) generation, and reporting paths that meet statutory deadlines. Personal data across self-hosted systems and downstream SaaS providers is governed under GDPR and the Swiss Federal Act on Data Protection (FADP) through Data Processing Agreements, defined retention schedules, and contributor erasure procedures across live databases, with cold-storage and immutable backups aging out under fixed retention windows. Because Public Platforms demonstrate TYPO3 in production, they must meet Web Content Accessibility Guidelines (WCAG) and European Accessibility Act requirements.

Third-party SaaS platforms and AI-assisted contributor tools must contractually exclude Association communications, private repositories, and embargoed security advisories from model training.

..  _t3a-it-strategy-2028-governance:

Governance, Service Lifecycle, and Transition
=============================================

Every service adopted by TYPO3 Units or committees must pass architectural review by the Ecosystem Unit before procurement or deployment, while the Board holds budget and strategic oversight. Each approved tool receives an operating category, integrates with the central identity provider, and uses Association-owned domains and backup policies. Unvetted SaaS accounts or standalone servers operating outside Association SSO and governance (Shadow IT) are not permitted.

Adding tools without retiring old ones creates permanent maintenance debt. When a service is superseded or loses active volunteer maintainership without qualifying for funded operation, it enters a structured sunset process. Project history is exported to static or read-only archives so community memory stays searchable, and the live runtime is decommissioned.

Moving legacy infrastructure into IaC, writing NOC runbooks, and consolidating domains is scheduled incrementally through 2028 so the transition itself does not burn out volunteers. Foundational work on domain consolidation, central identity, and NOC onboarding comes before migrating Public Platforms. Existing services hand over to external NOC coverage one by one only after their IaC definitions and operational runbooks pass review. New services may not launch in production until those requirements are in place.

Strategy execution is measured through four operational indicators reported to the Board: zero out-of-hours volunteer escalations for Public Platforms and the Shared Foundation, the share of production services covered by IaC and tested NOC runbooks, time to apply critical infrastructure and CMS security patches, and synthetic response-time parity across global regions.

The Board votes only on the strategy and governance defined in this document. A concrete execution plan covering the service register, operational metrics, milestones, and named owners will be elaborated separately with the Ecosystem Unit.
