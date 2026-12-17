---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-17"

keywords: databases-for-postgresql release notes gen 2

subcollection: databases-for-postgresql-gen2

content-type: release-note

---

{{site.data.keyword.attribute-definition-list}}

# Release notes for {{site.data.keyword.databases-for-postgresql}}
{: #postgresql-relnotes}

[Gen 2]{: tag-purple}

Use these release notes to learn about the latest updates to {{site.data.keyword.databases-for-postgresql}} that are grouped by date.
{: shortdesc}

## 17 December 2026
{: #cloud-databases-for-postgresql-gen2-17dec2026}
{: release-note}

Configurable backup retention duration now available
:  You can now configure how long independent backups are kept before they expire on {{site.data.keyword.databases-for-postgresql}} Gen 2. The default retention duration is 30 days, and you can set it from 7 to 60 days in the provisioning parameters of your database instance by using the CLI, API, or Terraform. The new setting applies only to backups that are created after the change. For more information, see [Configuring the database instance for independent backups](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-independent-backups&interface=cli#configuring-instance).

## 10 December 2026
{: #cloud-databases-for-postgresql-gen2-10dec2026}
{: release-note}

More regions available for {{site.data.keyword.databases-for-postgresql}} Gen 1 to Gen 2 migration
:  Migration from Gen 1 (Classic) to Gen 2 (VPC) is now available in the Sydney (`au-syd`), Osaka (`jp-osa`), Tokyo (`jp-tok`), Toronto (`ca-tor`), Madrid (`eu-es`), and London (`eu-gb`) regions, in addition to Washington (`us-east`), Dallas (`us-south`), and São Paulo (`br-sao`), for {{site.data.keyword.databases-for-postgresql}}. For more information, see [Migrating {{site.data.keyword.databases-for-postgresql}} from Gen 1 to Gen 2](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-migrating-postgresql-gen1-to-gen2&interface=cli).

## 5 November 2026
{: #cloud-databases-for-postgresql-gen2-05nov2026}
{: release-note}

New regions available for {{site.data.keyword.databases-for-postgresql}} Gen 1 to Gen 2 migration
:  Migration from Gen 1 (Classic) to Gen 2 (VPC) is now available in the `br-sao` and `us-south` regions, in addition to `us-east`, for {{site.data.keyword.databases-for-postgresql}}.

## 2 November 2026
{: #cloud-databases-for-postgresql-gen2-02nov2026}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 1 to Gen 2 migration is now generally available
:  Migration from Gen 1 (Classic) to Gen 2 (VPC) is now available for {{site.data.keyword.databases-for-postgresql}}. You can migrate by using the Migration Hub in the {{site.data.keyword.cloud_notm}} console, Terraform, the API, or the CLI. Both read replica and backup-and-restore migration paths are available. For more information, see [Migrating {{site.data.keyword.databases-for-postgresql}} from Gen 1 to Gen 2](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-migrating-postgresql-gen1-to-gen2&interface=cli).

## 21 October 2026
{: #cloud-databases-for-postgresql-gen2-21oct2026}
{: release-note}

Single-node deployments (Beta) now available for {{site.data.keyword.databases-for-postgresql}}
:  {{site.data.keyword.databases-for-postgresql}} now supports single-node deployments (Beta) in Frankfurt (eu-de). Single-node deployments provision a single database member instead of the default two-member high-availability configuration and are intended for development, testing, and proof-of-concept workloads. For more information, see [Single-node deployments (Beta) for {{site.data.keyword.databases-for-postgresql}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-provisioning&interface=ui#single-node-overview) and [Single-node deployments availability](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-single-node){: external}.

Customer-defined maintenance windows now available for {{site.data.keyword.databases-for-postgresql}}
:   You can now configure the days and start time for maintenance on your {{site.data.keyword.databases-for-postgresql}} deployment. Customer-defined maintenance windows allow you to schedule maintenance activities during times that align with your operational requirements while ensuring critical security, reliability, and platform updates are applied. For more information, see [Customer-defined maintenance windows](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-maintenance-windows&interface=cli).


## 12 October 2026
{: #databases-for-postgresql-gen2-12oct2026}
{: release-note}

Context-based restrictions (CBR) support now available
:  You can now use context-based restrictions (CBR) to restrict access to {{site.data.keyword.databases-for-postgresql}} resources based on network context, such as IP addresses, VPCs, and {{site.data.keyword.cloud}} services. For more information, see [Managing access with context-based restrictions](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-cbr&interface=ui).

## 7 October 2026
{: #databases-for-postgresql-gen2-07oct2026}
{: release-note}

Enhanced Bring Your Own Key (BYOK) experience in the provisioning UI
 : The provisioning experience now includes an updated encryption configuration component for customer-managed encryption keys through {{site.data.keyword.keymanagementservicefull}}. This update provides a more consistent key management experience during deployment creation. Learn more about [{{site.data.keyword.keymanagementserviceshort}} integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-key-protect&interface=uidocs/cloud-databases-gen2?topic=cloud-databases-gen2-key-protect&interface=ui) or provision a new [{{site.data.keyword.databases-for-postgresql}} Gen 2 deployment](https://cloud.ibm.com/databases/databases-for-postgresql/create){: external} with customer-managed encryption enabled.

## 30 September 2026
{: #databases-for-postgresql-gen2-30sep2026}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 2 is now available in all VPC multizone regions
: You can now deploy {{site.data.keyword.databases-for-postgresql}} Gen 2 in all supported {{site.data.keyword.cloud}} VPC multizone regions (MZRs). This release adds support for Toronto (ca-tor), Tokyo (jp-tok), Osaka (jp-osa), and Sao Paulo (br-sao). For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-overview-gen1-gen2#feature-differentiators).

## 16 September 2026
{: #databases-for-postgresql-gen2-16sep2026}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 2 is now available in Dallas and London
: {{site.data.keyword.databases-for-postgresql}} Gen 2 is now also available in Dallas (us-south) and London (eu-gb) in addition to Madrid (eu-es), Sydney (au-syd), Mumbai (in-mum), Chennai (in-che), and Montreal (ca-mon). For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-overview-gen1-gen2#feature-differentiators).

## 10 September 2026
{: #databases-for-postgresql-gen2-10sep2026}
{: release-note}

Customer-configurable server parameters now available
: {{site.data.keyword.databases-for-postgresql_full}} Gen 2 now supports 14 customer-configurable PostgreSQL server parameters. You can set parameters at provisioning time and update them on a running instance. The configurable parameters include connection limits, logging thresholds, memory allocation, WAL, and replication settings, and pgAudit classes. For more information, see [Changing your PostgreSQL configuration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-configure-parameters).

## 1 September 2026
{: #databases-for-postgresql-gen2-01sep2026}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 2 is now available in Madrid and Sydney
: {{site.data.keyword.databases-for-postgresql}} Gen 2 is now also available in Madrid (eu-es) and Sydney (au-syd) in addition to Mumbai (in-mum), Chennai (in-che) and Montreal (ca-mon). For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-overview-gen1-gen2#feature-differentiators).


## 6 July 2026
{: #databases-for-postgresql-gen2-06jul2026}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 2 is now available in Frankfurt
: {{site.data.keyword.databases-for-postgresql}} Gen 2 is now also available in Frankfurt (eu-de), in addition to Mumbai (in-mum), Chennai (in-che) and Montreal (ca-mon). For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-overview-gen1-gen2#feature-differentiators).


## 1 June 2026
{: #databases-for-postgresql-gen2-01jun2026}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 2 is now available in Mumbai
: {{site.data.keyword.databases-for-postgresql}} Gen 2 is now also available in Mumbai (in-mum), in addition to Chennai - Airtel (in-che) and Montreal (ca-mon). For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-overview-gen1-gen2#feature-differentiators).

## 2 March 2026
{: #databases-for-postgresql-gen2-02mar2026}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 2 is now available in Chennai
: {{site.data.keyword.databases-for-postgresql}} Gen 2 is now also available in Chennai - Airtel (in-che), in addition to Montreal (ca-mon). For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-overview-gen1-gen2#feature-differentiators).

## 26 February 2026
{: #databases-for-postgresql-gen2-26feb2026}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 2 is now generally available (GA)
: {{site.data.keyword.databases-for-postgresql}} Gen 2 is now available, offering the same fully managed {{site.data.keyword.databases-for-postgresql}} engine on newer VPC‑based infrastructure with improved security, networking, and more performant snapshot‑based backups. [Try {{site.data.keyword.databases-for-postgresql}} Gen 2 now](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-provisioning).

## 15 December 2025
{: #databases-for-postgresql-gen2-15dec2025}
{: release-note}

{{site.data.keyword.databases-for-postgresql}} Gen 2 is now available in beta
: Support for PostgreSQL v18: Built on VPC architecture with software-defined networking, delivering enhanced security, and flexibility.
: Now available in the Montreal region, giving developers early access to next-generation database innovation.
