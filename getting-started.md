---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-11"

keywords: postgresql gui, postgresql, postgres, postgresql cloud database, postgres getting started, Gen 2

subcollection: databases-for-postgresql-gen2

content-type: tutorial
services:
account-plan: paid
completion-time: 30m

---

{{site.data.keyword.attribute-definition-list}}

# Getting started with {{site.data.keyword.databases-for-postgresql}}
{: #getting-started}
{: toc-content-type="tutorial"}
{: toc-services=""}
{: toc-completion-time="30m"}

[Gen 2]{: tag-purple}

In this tutorial, provision {{site.data.keyword.databases-for-postgresql_full}} Gen 2, create a Manager user, connect through a VPE, and enable logging and monitoring.
{: shortdesc}

Follow these steps to complete the tutorial: {: ui}

* [Before you begin](#prereqs)
* [Step 1: Provision through the console](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=ui#provision_instance_ui)
* [Step 2: Creating the `Manager` user by using the console](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=ui#manager_user_ui)
* [Step 3: Create a connection by using the console](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=ui#private_connect_setup_ui)
* [Step 4: Connect {{site.data.keyword.mon_full_notm}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=ui#connect_monitoring_ui)
* [Step 5: Connect {{site.data.keyword.atracker_full}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=ui#activity_tracker_ui)
* [Next Steps](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=ui#next-steps)
{: ui}

Follow these steps to complete the tutorial: {: cli}

* [Before you begin](#prereqs)
* [Step 1: Provision through the CLI](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=cli#provision_instance_cli)
* [Step 2: Creating the `Manager` user by using the CLI](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=cli#manager_user_cli)
* [Step 3: Create a connection by using the CLI](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=cli#private_connect_setup_cli)
* [Step 4: Connect {{site.data.keyword.mon_full_notm}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=cli#connect_monitoring_cli)
* [Step 5: Connect {{site.data.keyword.atracker_full}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=cli#activity_tracker_cli)
* [Next Steps](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=cli#next-steps)
{: cli}

Follow these steps to complete the tutorial: {: api}

* [Before you begin](#prereqs)
* [Step 1: Provision through the API](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=api#provision_instance_api)
* [Step 2: Creating the `Manager` user by using the API](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=api#manager_user_api)
* [Step 3: Create a connection by using the API](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=api#private_connect_setup_api)
* [Step 4: Connect {{site.data.keyword.mon_full_notm}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=api#connect_monitoring_api)
* [Step 5: Connect {{site.data.keyword.atracker_full}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=api#activity_tracker_api)
* [Next Steps](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=api#next-steps)
{: api}

Follow these steps to complete the tutorial: {: terraform}

* [Before you begin](#prereqs)
* [Step 1: Provision through Terraform](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=terraform#provision_instance_tf)
* [Step 2: Creating the `Manager` user by using Terraform](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=terraform#manager_user_tf)
* [Step 3: Create a connection by using Terraform](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=terraform#private_connect_setup_tf)
* [Step 4: Connect {{site.data.keyword.mon_full_notm}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=terraform#connect_monitoring_tf)
* [Step 5: Connect {{site.data.keyword.atracker_full}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=terraform#activity_tracker_tf)
* [Next Steps](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-getting-started&interface=terraform#next-steps)
{: terraform}


## Before you begin
{: #prereqs}

* You need an [{{site.data.keyword.cloud_notm}} account](https://cloud.ibm.com/registration){: external}.


## Step 1: Provision through the console
{: #provision_instance_ui}
{: ui}

1. Log in to the {{site.data.keyword.cloud_notm}} console.
1. Click the [**{{site.data.keyword.databases-for-postgresql}} service**](https://cloud.ibm.com/catalog){: external} in the **catalog**.

1. In **Service details**, configure the following:
    - **Location** - Select a location that supports Gen 2
    - **Service name** - The name can be any string and is the name that is used on the web and in the CLI to identify the new instance.
    - **Resource group** - If you are organizing your services into resource groups. For more information, see [Managing resource groups](/docs/account?topic=account-rgs).

1. **Resource allocation** - Select an isolated compute instance with a certain amount of RAM and CPU cores. Changing resource allocation requires selecting a different host size. _Once provisioned, disk cannot be scaled down._
1. In **Service configuration**, configure the following:
    - **Database version** [Set only at deployment]{: tag-red} - The deployment version of your database. To ensure optimal performance, run the preferred version. The latest minor version is used automatically. For more information, see [Database versioning policy](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-versioning-policy&interface=ui){: external}.
    - **Encryption** - If you use [Key Protect](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-key-protect&interface=ui), an instance and key can be selected to encrypt the instance's disk. If you do not use your own key, the instance automatically creates and manages its own disk encryption key.

1. Click **Create**. The {{site.data.keyword.databases-for}} **Resource list** page opens.

1. When your instance has been provisioned, click the instance name to view more information.

As part of provisioning a new instance in {{site.data.keyword.cloud}}, you can use the service credential console page to create a user with different roles (Manager and Writer).
{: note}

{{site.data.keyword.databases-for-postgresql}} instances no longer include a default `admin` user. Instead, customers create a user with the `Manager` or `Writer` role using the {{site.data.keyword.cloud}} service credential interface in the UI or CLI. These users come with necessary credentials to connect to and manage the instance.


## Step 1: Provision through the CLI
{: #provision_instance_cli}
{: cli}

You can provision a {{site.data.keyword.databases-for-postgresql}} instance through the CLI. If you don't already have it, you need to install the [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-install-ibmcloud-cli).

1. Log in to {{site.data.keyword.cloud_notm}} with the following command:
{: #step2_login_qsg}

    ```sh
    ibmcloud login
    ```
    {: pre}

    If you use a federated user ID, it's important that you switch to a one-time passcode (`ibmcloud login --sso`), or use an API key (`ibmcloud --apikey key` or `@key_file`) to authenticate. For more information about how to log in using the CLI, see [General CLI (ibmcloud) commands](/docs/cli?topic=cli-ibmcloud_cli#ibmcloud_login) under `ibmcloud login`.

1. Create a {{site.data.keyword.databases-for-postgresql}} instance.
{: #step3_es_instance}

    Select one of the following methods:

    * To create an instance from the CLI on the Enterprise plan, run the following command:

        ```sh
        ibmcloud resource service-instance-create <INSTANCE_NAME> databases-for-postgresql standard-gen2 <LOCATION> -g <RESOURCE_GROUP>
        ```
        {: codeblock}

      This provisions a PG instance with the default of 2 members and 10 GB disk, as well as the smallest host flavor available in the location you selected.

      Alternatively, you can specify custom values for these parameters by passing in the parameters flag:

      ```sh
      ibmcloud resource service-instance-create <INSTANCE_NAME> databases-for-postgresql standard-gen2 <LOCATION> -g <RESOURCE_GROUP> -p '{"dataservices": {"postgresql": {"storage_gb": 40, "members": 3, "host_flavor": "bx3d.8x40"}}}'
      ```
      {: codeblock}

      This will provision a PG instance with 3 members, 40GB of storage per member running on hosts of flavor bx3d.8x40.

      If you pass in unsupported values, the `create` command will fail with a message indicating which values are invalid, for example, when passing in an unsupported number of members:

      ```Message: The broker for 'Databases for PostgreSQL' service returned error, [400, Bad Request] invalid members '5', allowed values: 2, 3. If this is unexpected, open a support ticket with the service to help troubleshoot the issue.```

      Or, an unsupported disk size:

      ```Message: The broker for 'Databases for PostgreSQL' service returned error, [400, Bad Request] invalid storage size '10000', only integer values between 10 and 9600 are allowed. If this is unexpected, open a support ticket with the service to help troubleshoot the issue.```

      Passing in any other key-value pairs that are not supported by the service will result in a corresponding error message as well.

      Supported parameters:

      - storage_gb (valid integer values between 10 and 9600, representing disk storage per member in GB)
      - members(valid integer values '2' and '3', indicating whether to run PG with 2 zone HA or 3 zone HA).
      - host_flavor(values depend on location)

   The fields in the command are described in the table that follows.

   | Field | Description | Flag |
   |-------|------------|------------|
   | `NAME` [Required]{: tag-red} | The instance name can be any string and is the name that is used on the web and in the CLI to identify the new instance. |  |
   | `SERVICE_NAME` [Required]{: tag-red} | Name or ID of the service. For {{site.data.keyword.databases-for-postgresql}}, use `databases-for-postgresql`. |  |
   | `SERVICE_PLAN_NAME` [Required]{: tag-red} | Standard plan (`standard`). |  |
   | `LOCATION` [Required]{: tag-red} | The location where you want to deploy. To retrieve a list of regions, use the `ibmcloud regions` command. |  |
   | `SERVICE_ENDPOINTS_TYPE` | Configure the [Service endpoints](/docs/cloud-databases?topic=cloud-databases-service-endpoints) of your instance, `private`. |  |
   | `RESOURCE_GROUP` | The Resource group name. The default value is `default`. | -g |
   | `--parameters` | JSON file or JSON string of parameters to create service instance. | -p |
   {: caption="Basic command format fields" caption-side="top"}

1. Use the following command to check the provisioning status:

   ```sh
   ibmcloud resource service-instance <INSTANCE_NAME>
   ```
   {: pre}


### Connect to your database with the CLI
{: #connecting-cli}
{: cli}

Find the appropriate commands to connect to your database from the CLI in [{{site.data.keyword.databases-for}} CLI Reference](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-cdb-reference) and [Connecting with psql](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-connecting-psql).

The `ibmcloud cdb deployment-connections` command handles everything that is involved in creating a CLI connection. For example, to connect to an instance named "example-postgres", use a command like:

```sh
ibmcloud cdb deployment-connections example-postgres --start
```
{: pre}

The command prompts for the `Manager` user password and then runs the `psql` CLI to connect to the database. To install the {{site.data.keyword.databases-for}} plug-in, see [Connecting with psql documentation here](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-connecting-psql).

### The `--parameters` parameter
{: #flags-params-service-endpoints}
{: cli}

The `service-instance-create` command supports a `-p` flag, which allows JSON-formatted parameters to be passed to the provisioning process. Some parameter values are Cloud Resource Names (CRNs), which uniquely identify a resource in the cloud. All parameter names and values are passed as strings.

For example, if a database is being provisioned from a particular backup and the new database instance needs a total of 9 GB of memory across three members, then the command to provision 3 GBs per member looks like:

```sh
ibmcloud resource service-instance-create databases-for-postgresql <SERVICE_NAME> standard us-south \
-p \ '{
  "backup_id": "crn:v1:blue:public:databases-for-postgresql:us-south:a/54e8ffe85dcedf470db5b5ee6ac4a8d8:1b8f53db-fc2d-4e24-8470-f82b15c71717:backup:06392e97-df90-46d8-98e8-cb67e9e0a8e6",
  "members_memory_allocation_mb": "3072"
}'
```
{: .pre}


## Step 1: Provision through the resource controller API
{: #provision_instance_api}
{: api}

Follow these steps to provision by using the [resource controller API](/docs/apis/resource-controller/resource-controller).

1. Obtain an [IAM token from your API token](https://cloud.ibm.com/apidocs/resource-controller/resource-controller#authentication){: external}.
1. You need to know the ID of the resource group to which you would like to deploy. This information is available through the [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-ibmcloud_commands_resource#ibmcloud_resource_groups).

   Use a command like:

   ```sh
   ibmcloud resource groups
   ```
   {: pre}

1. You need to know the region where you would like to deploy.

   To list all of the regions that instances can be provisioned into from the current region, use the [{{site.data.keyword.databases-for}} CLI](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-cdb-reference){: external}.

   The command looks like:

   ```sh
   ibmcloud cdb regions --json
   ```
   {: pre}

   Once you have all the information, [provision a new resource instance](https://cloud.ibm.com/apidocs/resource-controller/resource-controller#create-resource-instance){: external} with the {{site.data.keyword.cloud_notm}} resource controller.

   ```sh
   curl -X POST \
     https://resource-controller.cloud.ibm.com/v2/resource_instances \
     -H 'Authorization: Bearer <>' \
     -H 'Content-Type: application/json' \
       -d '{
       "name": "my-instance",
       "target": "blue-us-south",
       "resource_group": "5g9f447903254bb58972a2f3f5a4c711",
       "resource_plan_id": "databases-for-postgresql-standard"
     }'
   ```
   {: .pre}

   The parameters `name`, `target`, `resource_group`, and `resource_plan_id` are all required.
   {: required}

Supported parameters:

      - `storage_gb` (valid integer values are between 10 and 9600, representing disk storage per member in GB)
      - `members`(valid integer values are '2' and '3', indicating whether to run PG with two-zone HA or three-zone HA)
      - `host_flavor`(values depend on location).

## List of additional parameters
{: #provisioning-parameters-api}
{: api}

* `backup_id`- A CRN of a backup resource to restore from. The backup must be created by a database instance with the same service ID. The backup is loaded after provisioning and the new instance starts up that uses that data. A backup CRN is in the format `crn:v1:<...>:backup:<uuid>`. If omitted, the database is provisioned empty.
* `version` - The version of the database to be provisioned. If omitted, the database is created with the most recent major and minor version.
* `disk_encryption_key_crn` - The CRN of a KMS key ([{{site.data.keyword.keymanagementserviceshort}}](/docs/key-protect?topic=key-protect-about)), which is then used for disk encryption. A KMS key CRN is in the format `crn:v1:<...>:key:<id>`.
* `backup_encryption_key_crn` - The CRN of a KMS key (for example, [[{{site.data.keyword.keymanagementserviceshort}}](/docs/key-protect?topic=key-protect-about)), which is then used for backup encryption. A KMS key CRN is in the format `crn:v1:<...>:key:<id>`.

   To use a key for your backups, you must first [enable the service-to-service delegation](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-key-protect&interface=ui#key-byok).
   {: note}

* `service_endpoints` - The [Service endpoints](/docs/cloud-databases?topic=cloud-databases-service-endpoints) supported on your instance,`private`. This is a required parameter.


## Step 1: Provision through Terraform
{: #provision_instance_tf}
{: terraform}

Initialize your Terraform project:

```sh
terraform init
```
{: pre}

This downloads the {{site.data.keyword.cloud_notm}} provider plug-in and initializes your workspace.

Review the planned changes:

```sh
terraform plan
```
{: pre}

If the plan looks correct, apply the configuration:

```sh
terraform apply
```
{: pre}

Type `yes` when prompted to confirm. The provisioning process takes approximately 15-20 minutes.

If you are using short-lived OAuth tokens, the token might expire during the provisioning process, causing `terraform apply` to fail with an authentication error. If this occurs:

1. Mark the resource as successfully created:

    ```sh
    terraform untaint ibm_resource_instance.pg_demo
    ```
    {: pre}

2. Refresh your authentication by exporting a new `IC_API_KEY`.

3. Rerun the apply:

    ```sh
    terraform apply
    ```
    {: pre}

    You'll see output similar to:

    ```text
    database = "postgres"
    host_flavor = "bx3d.8x40"
    hostname = "0b917284-1ab8-4b44-8aa5-dceab4812863.private.uhp.ca-mon.postgresql.dataservices.appdomain.cloud"
    instance_crn = "crn:v1:bluemix:public:databases-for-postgresql:ca-mon:a/23b09aee04da4545b6e32805fa93249d:0b917284-1ab8-4b44-8aa5-dceab4812863::"
    instance_id = "0b917284-1ab8-4b44-8aa5-dceab4812863"
    instance_status = "active"
    members = "3"
    memory_gb = "40"
    pg_manager_password = "PASSWORD"
    pg_manager_psql = "postgres://ibmcloud_692fd265b48b4904a5dfdbe1dd218cb3:PASSWORD@0b917284-1ab8-4b44-8aa5-dceab4812863.private.uhp.ca-mon.postgresql.dataservices.appdomain.cloud:5432/postgres?sslmode=verify-full"
    pg_manager_role = "Manager"
    pg_manager_username = "ibmcloud_692fd265b48b4904a5dfdbe1dd218cb3"
    port = "5432"
    postgresql_cpu_count = "8"
    postgresql_version = "18"
    psql_connection_string = "PGUSER=$PGUSER PGPASSWORD=$PGPASSWORD PGSSLMODE=verify-full PGSSLROOTCERT=system psql 'host=0b917284-1ab8-4b44-8aa5-dceab4812863.private.uhp.ca-mon.postgresql.dataservices.appdomain.cloud port=5432 dbname=postgres'"
    storage_gb = "9600"
    ```
    {: screen}


## Step 2: Creating the `Manager` user by using the console
{: #manager_user_ui}
{: ui}

### The `Manager` user
{: #manager-user-ui-description}

As part of provisioning a new instance in {{site.data.keyword.cloud}}, you can use the service credential console page to create a user with different roles (Manager and Writer).

{{site.data.keyword.databases-for-postgresql}} instances no longer include a default admin user. Instead, you create a user with the `Manager` or `Writer` role using the {{site.data.keyword.cloud}} service credential interface in the UI or CLI. These users come with necessary credentials to connect to and manage the instance.

The `Manager` user functions as a admin-like user and is automatically granted the PostgreSQL default role `pg_monitor`, which provides access to monitoring views and functions within the database. The created user has the CREATEROLE and CREATEDB privileges, inheriting permissions from both `ibm_admin` and `ibm_writer`, enabling broader access and management capabilities within the deployment.

The `Manager` user (admin-like) comes with the following roles:

```sh
pg_read_all_data
pg_write_all_data
pg_monitor
pg_read_all_settings
pg_read_all_stats
pg_stat_scan_tables
pg_signal_backend
pg_checkpoint
pg_create_subscription
```
{: pre}

When the `Manager` user (admin-like) creates a resource in a database, like a table, the user owns that object. Resources that are created by the `Manager` user are not accessible by other users, unless you explicitly grant permissions to them.

The biggest difference between the `Manager` user and any other users you add to your instance is the [`pg_monitor`](https://www.postgresql.org/docs/current/default-roles.html){: external} and [`pg_signal_backend`](https://www.postgresql.org/docs/current/default-roles.html){: external} roles. The `pg_monitor` role provides a set of permissions that makes the `Manager` user appropriate for monitoring the database server. The `pg_signal_backend` role provides the `Manager` user the ability to send signals to cancel queries and connections that are initiated by other users. It is not able to send signals to processes owned by superusers.

You can also use the `Manager` user to grant roles to other users on your instance.

To expose the ability to cancel queries to other database users, grant the pg_signal_backend role from the `Manager` user. Use a command like:

```sql
GRANT pg_signal_backend TO joe;
```
{: .pre}

To set up a specific monitoring user, `mary`, use a command like:

```sql
GRANT pg_monitor TO mary;
```
{: .pre}

### Change the user password in the console
{: #user-management-set-manager-password-ui}
{: ui}

Changing the user password is not supported in the {{site.data.keyword.cloud_notm}} console on Gen 2.


## Step 2: Creating the `Manager` user by using the CLI
{: #manager_user_cli}
{: cli}

{{site.data.keyword.databases-for-postgresql}} instances no longer include a default admin user. Instead, you create a user with the `Manager` or `Writer` role using the {{site.data.keyword.cloud}} service credential interface in the UI or CLI. These users come with necessary credentials to connect to and manage the instance.

The `Manager` user functions as a admin-like user and is automatically granted the PostgreSQL default role `pg_monitor`, which provides access to monitoring views and functions within the database. The created user has the CREATEROLE and CREATEDB privileges, inheriting permissions from both `ibm_admin` and `ibm_writer`, enabling broader access and management capabilities within the deployment.

Use one of the following commands from the {{site.data.keyword.cloud_notm}} CLI {{site.data.keyword.databases-for}} plug-in to create the `Manager` user.

```sh
ibmcloud resource service-key-create <service_key_name> --instance-name <instance_name> -p '{"role_crn": "crn:v1:bluemix:public:iam::::serviceRole:Manager"}'
```
{: pre}

```sh
ibmcloud resource service-key-create <service_key_name> --instance-id <guid> -p '{"role_crn": "crn:v1:bluemix:public:iam::::serviceRole:Manager"}'
```
{: pre}


These commands can be used when creating a user with either the Writer or Manager role. In this example, the command creates a PostgreSQL user (ibmcloud_d0388…) with CREATEROLE and CREATEDB privileges. This user inherits permissions from both `ibm_admin` and `ibm_writer`, enabling broader access and management capabilities within the instance.

| rolname | rolsuper | rolinherit | rolcreaterole | rolcreatedb | rolcanlogin | memberof |
|---|---|---|---|---|---|----|
| ibm_admin  |   | ![Checkmark icon](../icons/checkmark-icon.svg "Yes")  |  |  |  | {pg_read_all_data,pg_write_all_data,pg_monitor,pg_read_all_settings,pg_read_all_stats,pg_stat_scan_tables,pg_signal_backend,pg_checkpoint,pg_create_subscription} |
| ibm_monitoring | | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") |  |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes")  | {pg_use_reserved_connections} |
| ibm_rest |   |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {pg_use_reserved_connections,ibm_admin,ibm_writer,ibmcloud_d0388c96d13841b1b45f1039c73ea6c7} |
| ibm_rewind |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes")  |  |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {} |
| ibm_superuser | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {} |
| ibm_writer |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") |  |  |  | {pg_read_all_data,pg_write_all_data} |
| ibmcloud_d0388c96d13841b1b45f1039c73ea6c7 |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {ibm_admin,ibm_writer} |
{: caption="`ibm_admin` and `ibm_writer` permissions" caption-side="top"}

Similarly, for creating a user with the `Writer` role, use the following command, updating the 'role_crn' to 'Writer' instead of 'Manager:

```sh
ibmcloud resource service-key-create <service_key_name> --instance-name <INSTANCE_NAME> -p '{"role_crn": "crn:v1:bluemix:public:iam::::serviceRole:Writer"}'
```
{: pre}

The user (`ibmcloud_b153...`) with `writer` role inherits the `ibm_writer` permissions:

|rolname | rolsuper | rolinherit | rolcreaterole | rolcreatedb | rolcanlogin | memberof |
|---|---|---|---|---|---|---|
| ibm_admin |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") |  |  |  | {pg_read_all_data,pg_write_all_data,pg_monitor,pg_read_all_settings,pg_read_all_stats,pg_stat_scan_tables,pg_signal_backend,pg_checkpoint,pg_create_subscription}|
| ibm_monitoring |  |  |  |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {pg_monitor,pg_use_reserved_connections} |
| ibm_replication |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") |  |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {pg_use_reserved_connections} |
| ibm_rest |  |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {pg_use_reserved_connections,ibm_admin,ibm_writer,ibmcloud_b153b496ae5a41a08a27db730e43b835} |
| ibm_rewind |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") |  |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {} |
| ibm_superuser | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {} |
| ibm_writer |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") |  |  |  | {pg_read_all_data,pg_write_all_data} |
| ibmcloud_b153b496ae5a41a08a27db730e43b835 |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") |  |  | ![Checkmark icon](../icons/checkmark-icon.svg "Yes") | {ibm_writer} |
{: caption="`ibm_writer`permissions" caption-side="top"}

### Delete the user in the CLI
{: #manager_user_del_cli}
{: cli}

Use the following command from the {{site.data.keyword.cloud_notm}} CLI {{site.data.keyword.databases-for}} plug-in to delete the created user.

```sh
ibmcloud resource service-key-delete <service_key_name>
```
{: pre}

### Change the Manager password in the CLI
{: #manager_pw_set_cli}
{: cli}

Changing a user password is not supported in the CLI on Gen 2. However, you can update a password using tools, such as `psql` by executing the following command:

```sh
ALTER ROLE username WITH PASSWORD 'new_password';
```
{: pre}


### Connect to your database with the CLI
{: #connecting-cli-2}
{: cli}

Find the appropriate commands to connect to your database from the CLI in [{{site.data.keyword.databases-for}} CLI Reference](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-cdb-reference) and [Connecting with psql](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-connecting-psql).

The `ibmcloud cdb deployment-connections` command handles everything that is involved in creating a CLI connection. For example, to connect to an instance named "example-postgres", use a command like:

```sh
ibmcloud cdb deployment-connections example-postgres --start
```
{: pre}

The command prompts for the `Manager` user password and then runs the `psql` CLI to connect to the database. To install the {{site.data.keyword.databases-for}} plug-in, see [Connecting with psql documentation here](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-connecting-psql).

### The `--parameters` parameter
{: #flags-params-service-endpoints-2}
{: cli}

The `service-instance-create` command supports a `-p` flag, which allows JSON-formatted parameters to be passed to the provisioning process. Some parameter values are Cloud Resource Names (CRNs), which uniquely identify a resource in the cloud. All parameter names and values are passed as strings.

For example, if a database is being provisioned from a particular backup and the new database instance needs a total of 9 GB of memory across three members, then the command to provision 3 GBs per member looks like:

```sh
ibmcloud resource service-instance-create databases-for-postgresql <SERVICE_NAME> standard us-south \
-p \ '{
  "backup_id": "crn:v1:blue:public:databases-for-postgresql:us-south:a/54e8ffe85dcedf470db5b5ee6ac4a8d8:1b8f53db-fc2d-4e24-8470-f82b15c71717:backup:06392e97-df90-46d8-98e8-cb67e9e0a8e6",
  "members_memory_allocation_mb": "3072"
}'
```
{: .pre}


### Users created with `psql`
{: #user-management-psql}
{: cli}

You can bypass creating users through the {{site.data.keyword.cloud_notm}} entirely, and create users directly in PostgreSQL with `psql`. This allows you to use PostgreSQL's native [role and user management](https://www.postgresql.org/docs/current/database-roles.html){: external}. Users and roles created in `psql` must have all of their privileges set manually, as well as privileges to the objects that they create.

Users that are created directly in PostgreSQL do not appear in _Service credentials_, but you can [add them](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-connection-strings&interface=ui) if you choose.

Note that these users are not integrated with IAM controls, even if added to _Service credentials_.
{: .tip}

### Additional users and connection strings
{: #creating_users}
{: cli}

Access to your {{site.data.keyword.databases-for-postgresql}} instance is not restricted to users with `Manager` privileges only. Any user having appropriate permissions, whether created through the CLI, with the [{{site.data.keyword.databases-for}} CLI plug-in](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-cdb-reference), or by using `psql`, can also access the database instance.

All users on your instance can use the connection strings, including connection strings for private endpoints.

When you create a user, it is assigned certain database roles and privileges. These privileges include the ability to log in, create databases, and create other users.


## Step 2: Creating the `Manager` user by using the API
{: #manager_user_api}
{: api}

As part of provisioning a new instance in {{site.data.keyword.cloud}}, you can use the service credential console page to create a user with different roles (Manager and Writer).

{{site.data.keyword.databases-for-postgresql}} instances no longer include a default admin user. Instead, you create a user with the `Manager` or `Writer` role using the {{site.data.keyword.cloud}} service credential interface in the UI or CLI. These users come with necessary credentials to connect to and manage the instance.

The `Manager` user functions as a admin-like user and is automatically granted the PostgreSQL default role `pg_monitor`, which provides access to monitoring views and functions within the database. The created user has the CREATEROLE and CREATEDB privileges, inheriting permissions from both `ibm_admin` and `ibm_writer`, enabling broader access and management capabilities within the deployment.

The `Manager` user (admin-like) comes with the following roles:

```sh
pg_read_all_data
pg_write_all_data
pg_monitor
pg_read_all_settings
pg_read_all_stats
pg_stat_scan_tables
pg_signal_backend
pg_checkpoint
pg_create_subscription
```
{: pre}

When the `Manager` user (admin-like) creates a resource in a database, like a table, the user owns that object. Resources that are created by the `Manager` user are not accessible by other users, unless you explicitly grant permissions to them.

The biggest difference between the `Manager` user and any other users you add to your instance is the [`pg_monitor`](https://www.postgresql.org/docs/current/default-roles.html){: external} and [`pg_signal_backend`](https://www.postgresql.org/docs/current/default-roles.html){: external} roles. The `pg_monitor` role provides a set of permissions that makes the `Manager` user appropriate for monitoring the database server. The `pg_signal_backend` role provides the `Manager` user the ability to send signals to cancel queries and connections that are initiated by other users. It is not able to send signals to processes owned by superusers.

You can also use the `Manager` user to grant roles to other users on your instance.

To expose the ability to cancel queries to other database users, grant the pg_signal_backend role from the `Manager` user. Use a command like:

```sql
GRANT pg_signal_backend TO joe;
```
{: .pre}

To set up a specific monitoring user, `mary`, use a command like:

```sql
GRANT pg_monitor TO mary;
```
{: .pre}


## Step 2: Creating the `Manager` user by using Terraform
{: #manager_user_tf}
{: terraform}

As part of provisioning a new instance in {{site.data.keyword.cloud}}, you can use the service credential console page to create a user with different roles (Manager and Writer).

{{site.data.keyword.databases-for-postgresql}} instances no longer include a default admin user. Instead, you create a user with the `Manager` or `Writer` role using the {{site.data.keyword.cloud}} service credential interface in the UI or CLI. These users come with necessary credentials to connect to and manage the instance.

The `Manager` user functions as a admin-like user and is automatically granted the PostgreSQL default role `pg_monitor`, which provides access to monitoring views and functions within the database. The created user has the CREATEROLE and CREATEDB privileges, inheriting permissions from both `ibm_admin` and `ibm_writer`, enabling broader access and management capabilities within the deployment.

The `Manager` user (admin-like) comes with the following roles:

```sh
pg_read_all_data
pg_write_all_data
pg_monitor
pg_read_all_settings
pg_read_all_stats
pg_stat_scan_tables
pg_signal_backend
pg_checkpoint
pg_create_subscription
```
{: pre}

When the `Manager` user (admin-like) creates a resource in a database, like a table, the user owns that object. Resources that are created by the `Manager` user are not accessible by other users, unless you explicitly grant permissions to them.

The biggest difference between the `Manager` user and any other users you add to your instance is the [`pg_monitor`](https://www.postgresql.org/docs/current/default-roles.html){: external} and [`pg_signal_backend`](https://www.postgresql.org/docs/current/default-roles.html){: external} roles. The `pg_monitor` role provides a set of permissions that makes the `Manager` user appropriate for monitoring the database server. The `pg_signal_backend` role provides the `Manager` user the ability to send signals to cancel queries and connections that are initiated by other users. It is not able to send signals to processes owned by superusers.

You can also use the `Manager` user to grant roles to other users on your instance.

To expose the ability to cancel queries to other database users, grant the pg_signal_backend role from the `Manager` user. Use a command like:

```sql
GRANT pg_signal_backend TO joe;
```
{: .pre}

To set up a specific monitoring user, `mary`, use a command like:

```sql
GRANT pg_monitor TO mary;
```
{: .pre}


## Step 3: Create a connection by using the console
{: #private_connect_setup_ui}
{: ui}

The **Connect** tab in Gen 2 provides guided instructions for creating a secure connection to your {{site.data.keyword.databases-for-postgresql}} deployment.

Because Gen 2 supports **private endpoints only**, all connections are established through the {{site.data.keyword.cloud}} private network. The _Create a connection_ view walks you through the required setup to connect securely from your infrastructure, such as a Virtual Server Instance (VSI), by using Virtual Private Endpoint (VPE) gateway.

This guided experience is designed to help you configure a production-ready, secure connection without exposing your database to the public internet.

Also, the sections below provide a clear overview of how a connection is established within the VPC environment.

* [Create a VPC](https://cloud.ibm.com/infrastructure/network/vpcs/){: external} (Virtual Private Cloud): A VPC is your own isolated network within {{site.data.keyword.cloud}} where you can securely run resources.
* [Generate an SSH key](https://cloud.ibm.com/infrastructure/compute/sshKeys/){: external}: SSH keys allow you to securely connect to your virtual servers.
* [Provision a Virtual Server Instance (VSI)](https://cloud.ibm.com/infrastructure/compute/vs/){: external}: A VSI is your cloud-based server where applications and workloads will run.
* [Reserve a floating IP for your VSI](https://cloud.ibm.com/infrastructure/network/floatingIPs/){: external}: A floating IP is a public IP address that lets you access your VSI from the internet.
* [Create a Virtual Private Endpoint (VPE)](https://cloud.ibm.com/infrastructure/network/endpointGateways/){: external}: A VPE provides secure, private connectivity to {{site.data.keyword.cloud_notm}} services.

## Step 3: Create a connection by using the CLI
{: #private_connect_setup_cli}
{: cli}

The **Connect** tab in Gen 2 provides guided instructions for creating a secure connection to your {{site.data.keyword.databases-for-postgresql}} deployment.

Because Gen 2 supports **private endpoints only**, all connections are established through the {{site.data.keyword.cloud}} private network. The _Create a connection_ view walks you through the required setup to connect securely from your infrastructure, such as a Virtual Server Instance (VSI), by using Virtual Private Endpoint (VPE) gateway.

This guided experience is designed to help you configure a production-ready, secure connection without exposing your database to the public internet.

Also, the sections below provide a clear overview of how a connection is established within the VPC environment.

* [Create a VPC](https://cloud.ibm.com/infrastructure/network/vpcs/){: external} (Virtual Private Cloud): A VPC is your own isolated network within {{site.data.keyword.cloud}} where you can securely run resources.
* [Generate an SSH key](https://cloud.ibm.com/infrastructure/compute/sshKeys/){: external}: SSH keys allow you to securely connect to your virtual servers.
* [Provision a Virtual Server Instance (VSI)](https://cloud.ibm.com/infrastructure/compute/vs/){: external}: A VSI is your cloud-based server where applications and workloads will run.
* [Reserve a floating IP for your VSI](https://cloud.ibm.com/infrastructure/network/floatingIPs/){: external}: A floating IP is a public IP address that lets you access your VSI from the internet.
* [Create a Virtual Private Endpoint (VPE)](https://cloud.ibm.com/infrastructure/network/endpointGateways/){: external}: A VPE provides secure, private connectivity to {{site.data.keyword.cloud_notm}} services.


## Step 3: Create a connection by using the API
{: #private_connect_setup_api}
{: api}

The **Connect** tab in Gen 2 provides guided instructions for creating a secure connection to your {{site.data.keyword.databases-for-postgresql}} deployment.

Because Gen 2 supports **private endpoints only**, all connections are established through the {{site.data.keyword.cloud}} private network. The _Create a connection_ view walks you through the required setup to connect securely from your infrastructure, such as a Virtual Server Instance (VSI), by using Virtual Private Endpoint (VPE) gateway.

This guided experience is designed to help you configure a production-ready, secure connection without exposing your database to the public internet.

Also, the sections below provide a clear overview of how a connection is established within the VPC environment.

* [Create a VPC](https://cloud.ibm.com/infrastructure/network/vpcs/){: external} (Virtual Private Cloud): A VPC is your own isolated network within {{site.data.keyword.cloud}} where you can securely run resources.
* [Generate an SSH key](https://cloud.ibm.com/infrastructure/compute/sshKeys/){: external}: SSH keys allow you to securely connect to your virtual servers.
* [Provision a Virtual Server Instance (VSI)](https://cloud.ibm.com/infrastructure/compute/vs/){: external}: A VSI is your cloud-based server where applications and workloads will run.
* [Reserve a floating IP for your VSI](https://cloud.ibm.com/infrastructure/network/floatingIPs/){: external}: A floating IP is a public IP address that lets you access your VSI from the internet.
* [Create a Virtual Private Endpoint (VPE)](https://cloud.ibm.com/infrastructure/network/endpointGateways/){: external}: A VPE provides secure, private connectivity to {{site.data.keyword.cloud_notm}} services.


## Step 3: Create a connection by using Terraform
{: #private_connect_setup_tf}
{: terraform}

The **Connect** tab in Gen 2 provides guided instructions for creating a secure connection to your {{site.data.keyword.databases-for-postgresql}} deployment.

Because Gen 2 supports **private endpoints only**, all connections are established through the {{site.data.keyword.cloud}} private network. The _Create a connection_ view walks you through the required setup to connect securely from your infrastructure, such as a Virtual Server Instance (VSI), by using Virtual Private Endpoint (VPE) gateway.

This guided experience is designed to help you configure a production-ready, secure connection without exposing your database to the public internet.

Also, the sections below provide a clear overview of how a connection is established within the VPC environment.

* [Create a VPC](https://cloud.ibm.com/infrastructure/network/vpcs/){: external} (Virtual Private Cloud): A VPC is your own isolated network within {{site.data.keyword.cloud}} where you can securely run resources.
* [Generate an SSH key](https://cloud.ibm.com/infrastructure/compute/sshKeys/){: external}: SSH keys allow you to securely connect to your virtual servers.
* [Provision a Virtual Server Instance (VSI)](https://cloud.ibm.com/infrastructure/compute/vs/){: external}: A VSI is your cloud-based server where applications and workloads will run.
* [Reserve a floating IP for your VSI](https://cloud.ibm.com/infrastructure/network/floatingIPs/){: external}: A floating IP is a public IP address that lets you access your VSI from the internet.
* [Create a Virtual Private Endpoint (VPE)](https://cloud.ibm.com/infrastructure/network/endpointGateways/){: external}: A VPE provides secure, private connectivity to {{site.data.keyword.cloud_notm}} services.


### Connect with psql
{: #tf_connect_psql}
{: terraform}

Ensure you have PostgreSQL client tools installed. Check your `psql` version:

```sh
psql --version
```
{: pre}

You should see version 17 or higher:

```text
psql (PostgreSQL) 17.x
```
{: screen}

Retrieve the connection string from your Terraform outputs:

```sh
terraform output -raw pg_manager_psql
```
{: pre}

Connect to your database using the output connection string.

Use single quotes around the connection string to properly handle special characters in the password.
{: important}

```sh
psql 'postgresql://ibmcloud_user:lXcjb8q-2)ItFOq7l5)KtLgj%PmhFN,)@host:5432/postgres?sslmode=verify-full'
```
{: pre}

Once connected, you see the PostgreSQL prompt:

```text
postgres=>
```
{: screen}

Alternatively, retrieve the indivual connection details:

```sh
terraform output -raw pg_manager_username
terraform output -raw pg_manager_password
terraform output -raw hostname
terraform output -raw port
```
{: pre}


### Clean up resources
{: #tf_clean_up}
{: terraform}

To destroy the infrastructure when you're done:

```sh
terraform destroy
```
{: pre}

Type `yes` to confirm deletion of all resources.
{: important}



## Step 4: Connect {{site.data.keyword.mon_full_notm}} through the console
{: #connect_monitoring_ui}
{: ui}

You can use {{site.data.keyword.mon_full_notm}} to get operational visibility into the performance and health of your applications, services, and platforms. {{site.data.keyword.mon_full_notm}} provides administrators, DevOps teams, and developers full stack telemetry with advanced features to monitor and troubleshoot, define alerts, and design custom dashboards.

For more information about how to use {{site.data.keyword.monitoringshort}} with {{site.data.keyword.databases-for-postgresql}}, see [Monitoring integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-monitoring&interface=ui).

You cannot connect {{site.data.keyword.mon_full_notm}} by using the CLI. Use the console to complete this task. For more information, see [Monitoring integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-monitoring&interface=ui).
{: note}


## Step 4: Connect {{site.data.keyword.mon_full_notm}} through the CLI
{: #connect_monitoring_cli}
{: cli}

You can use {{site.data.keyword.mon_full_notm}} to get operational visibility into the performance and health of your applications, services, and platforms. {{site.data.keyword.mon_full_notm}} provides administrators, DevOps teams, and developers full stack telemetry with advanced features to monitor and troubleshoot, define alerts, and design custom dashboards.

For more information about how to use {{site.data.keyword.monitoringshort}} with {{site.data.keyword.databases-for-postgresql}}, see [Monitoring integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-monitoring&interface=ui).

You cannot connect {{site.data.keyword.mon_full_notm}} by using the CLI. Use the console to complete this task. For more information, see [Monitoring integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-monitoring&interface=ui).
{: note}


## Step 4: Connect {{site.data.keyword.mon_full_notm}} through the API
{: #connect_monitoring_api}
{: api}

You can use {{site.data.keyword.mon_full_notm}} to get operational visibility into the performance and health of your applications, services, and platforms. {{site.data.keyword.mon_full_notm}} provides administrators, DevOps teams, and developers full stack telemetry with advanced features to monitor and troubleshoot, define alerts, and design custom dashboards.

For more information about how to use {{site.data.keyword.monitoringshort}} with {{site.data.keyword.databases-for-postgresql}}, see [Monitoring integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-monitoring&interface=ui).

You cannot connect {{site.data.keyword.mon_full_notm}} by using the CLI. Use the console to complete this task. For more information, see [Monitoring integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-monitoring&interface=ui).
{: note}


## Step 4: Connect {{site.data.keyword.mon_full_notm}} through Terraform
{: #connect_monitoring_tf}
{: terraform}

You can use {{site.data.keyword.mon_full_notm}} to get operational visibility into the performance and health of your applications, services, and platforms. {{site.data.keyword.mon_full_notm}} provides administrators, DevOps teams, and developers full stack telemetry with advanced features to monitor and troubleshoot, define alerts, and design custom dashboards.

For more information about how to use {{site.data.keyword.monitoringshort}} with {{site.data.keyword.databases-for-postgresql}}, see [Monitoring integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-monitoring&interface=ui).

You cannot connect {{site.data.keyword.mon_full_notm}} by using the CLI. Use the console to complete this task. For more information, see [Monitoring integration](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-monitoring&interface=ui).
{: note}


## Step 5: Connect {{site.data.keyword.atracker_full_notm}}
{: #activity_tracker_ui}
{: ui}

{{site.data.keyword.atracker_full}} allows you to view, and audit service activity to comply with corporate policies and industry regulations. {{site.data.keyword.atracker_short}} records user-initiated activities that change the state of a service in {{site.data.keyword.cloud_notm}}. Use {{site.data.keyword.atracker_short}} to track how users and applications interact with the {{site.data.keyword.databases-for-postgresql}} service.

To get up and running with {{site.data.keyword.atracker_full_notm}}, see [Getting started with {{site.data.keyword.atracker_full_notm}}](/docs/atracker?topic=atracker-getting-started){: external}.

{{site.data.keyword.atracker_short}} can have only one instance per location. To view events, you must access the web UI of the {{site.data.keyword.atracker_short}} service in the same location where your service instance is available. For more information, see [Launch the web UI](/docs/cloud-logs?topic=cloud-logs-getting-started){: external}.

For more information about events specific to {{site.data.keyword.databases-for-postgresql}}, see [{{site.data.keyword.atracker_short}} events](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-at_events&interface=api).

Events are formatted according to the Cloud Auditing Data Federation (CADF) standard. For further details of the information they include, see [CADF standard](/docs/atracker?topic=atracker-event){: external}.

You cannot connect {{site.data.keyword.atracker_short}} by using the CLI. Use the console to complete this task. For more information, see [Activity tracking events](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-at_events&interface=api).
{: note}


## Step 5: Connect {{site.data.keyword.atracker_full_notm}} through the CLI
{: #activity_tracker_cli}
{: cli}

{{site.data.keyword.atracker_full}} allows you to view, and audit service activity to comply with corporate policies and industry regulations. {{site.data.keyword.atracker_short}} records user-initiated activities that change the state of a service in {{site.data.keyword.cloud_notm}}. Use {{site.data.keyword.atracker_short}} to track how users and applications interact with the {{site.data.keyword.databases-for-postgresql}} service.

To get up and running with {{site.data.keyword.atracker_full_notm}}, see [Getting started with {{site.data.keyword.atracker_full_notm}}](/docs/atracker?topic=atracker-getting-started){: external}.

{{site.data.keyword.atracker_short}} can have only one instance per location. To view events, you must access the web UI of the {{site.data.keyword.atracker_short}} service in the same location where your service instance is available. For more information, see [Launch the web UI](/docs/cloud-logs?topic=cloud-logs-getting-started){: external}.

For more information about events specific to {{site.data.keyword.databases-for-postgresql}}, see [{{site.data.keyword.atracker_short}} events](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-at_events&interface=api).

Events are formatted according to the Cloud Auditing Data Federation (CADF) standard. For further details of the information they include, see [CADF standard](/docs/atracker?topic=atracker-event){: external}.

You cannot connect {{site.data.keyword.atracker_short}} by using the CLI. Use the console to complete this task. For more information, see [Activity tracking events](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-at_events&interface=api).
{: note}


## Step 5: Connect {{site.data.keyword.atracker_full}} through the API
{: #activity_tracker_api}
{: api}

{{site.data.keyword.atracker_full}} allows you to view, and audit service activity to comply with corporate policies and industry regulations. {{site.data.keyword.atracker_short}} records user-initiated activities that change the state of a service in {{site.data.keyword.cloud_notm}}. Use {{site.data.keyword.atracker_short}} to track how users and applications interact with the {{site.data.keyword.databases-for-postgresql}} service.

To get up and running with {{site.data.keyword.atracker_full_notm}}, see [Getting started with {{site.data.keyword.atracker_full_notm}}](/docs/atracker?topic=atracker-getting-started){: external}.

{{site.data.keyword.atracker_short}} can have only one instance per location. To view events, you must access the web UI of the {{site.data.keyword.atracker_short}} service in the same location where your service instance is available. For more information, see [Launch the web UI](/docs/cloud-logs?topic=cloud-logs-getting-started){: external}.

For more information about events specific to {{site.data.keyword.databases-for-postgresql}}, see [{{site.data.keyword.atracker_short}} events](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-at_events&interface=api).

Events are formatted according to the Cloud Auditing Data Federation (CADF) standard. For further details of the information they include, see [CADF standard](/docs/atracker?topic=atracker-event){: external}.

You cannot connect {{site.data.keyword.atracker_short}} by using the CLI. Use the console to complete this task. For more information, see [Activity tracking events](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-at_events&interface=api).
{: note}


## Step 5: Connect {{site.data.keyword.atracker_full_notm}} through Terraform
{: #activity_tracker_tf}
{: terraform}

{{site.data.keyword.atracker_full}} allows you to view, and audit service activity to comply with corporate policies and industry regulations. {{site.data.keyword.atracker_short}} records user-initiated activities that change the state of a service in {{site.data.keyword.cloud_notm}}. Use {{site.data.keyword.atracker_short}} to track how users and applications interact with the {{site.data.keyword.databases-for-postgresql}} service.

To get up and running with {{site.data.keyword.atracker_full_notm}}, see [Getting started with {{site.data.keyword.atracker_full_notm}}](/docs/atracker?topic=atracker-getting-started){: external}.

{{site.data.keyword.atracker_short}} can have only one instance per location. To view events, you must access the web UI of the {{site.data.keyword.atracker_short}} service in the same location where your service instance is available. For more information, see [Launch the web UI](/docs/cloud-logs?topic=cloud-logs-getting-started){: external}.

For more information about events specific to {{site.data.keyword.databases-for-postgresql}}, see [{{site.data.keyword.atracker_short}} events](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-at_events&interface=api).

Events are formatted according to the Cloud Auditing Data Federation (CADF) standard. For further details of the information they include, see [CADF standard](/docs/atracker?topic=atracker-event){: external}.

You cannot connect {{site.data.keyword.atracker_short}} by using the CLI. Use the console to complete this task. For more information, see [Activity tracking events](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-at_events&interface=api).
{: note}


## Next steps
{: #next-steps}

- If you are using {{site.data.keyword.databases-for-postgresql}} for the first time, see the [official {{site.data.keyword.databases-for-postgresql}} documentation](https://www.postgresql.org/docs/){: external}.


- Connect your instance to [IBM Cloud Log Analysis](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-logging&interface=ui) and [IBM Cloud Monitoring](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-monitoring&interface=ui) for observability and alerting.
- Connect to and manage your databases and data with {{site.data.keyword.databases-for-postgresql}}'s CLI tool [`psql`](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-connecting-psql).
- Looking for more tools on managing your databases? Connect to your instance with the following tools:

    - [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-install-ibmcloud-cli){: external}
    - [{{site.data.keyword.databases-for}} CLI](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-cdb-reference){: external}
    - [{{site.data.keyword.databases-for}} API](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-api){: external}
    - 
- If you plan to use {{site.data.keyword.databases-for-postgresql}} for your applications, see:
 
    - [Connecting an external application](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-external-app)
    - [Connecting an {{site.data.keyword.cloud_notm}} application](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-ibmcloud-app)

- To ensure the stability of your applications and your databases, see:

    - [High availability](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-ha-dr)
    - [Performance](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-performance&interface=ui)
