## Objective
The objective of this document is to define the REST API for w3af.

## The basic features
We're going to focus on delivering the most basic functionality: configure a scan, start, get status, pause, stop and read identified vulnerabilities. Any other features will be implemented in next versions.

## Authentication
Basic HTTP authentication will be required to access the API

## Authorization
There won't be any concept of users nor permissions. If the user has the credentials he'll have access to all the information.

## Persistence
Scan results will be removed each time you start a new scan, or shutdown the `w3af_api` process.

## Method to be exposed via API

Before reading the list, please note that the methods might not be exposed one-to-one. In other words, there might be two or more methods listed below which are going to be called when accessing one REST API path.

### w3afCore.py
 * [start](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/w3afCore.py#L146)
 * [stop](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/w3afCore.py#L291)
 * [pause](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/w3afCore.py#L345)

### plugins.py
 * [set_plugin_options](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/plugins.py#L90)
 * [get_plugin_options](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/plugins.py#L110)
 * [get_all_enabled_plugins](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/plugins.py#L126)
 * [get_enabled_plugins](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/plugins.py#L129)
 * [set_plugins](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/plugins.py#L132)
 * [get_plugin_list](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/plugins.py#L232)

### status.py
 * [get_status](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/status.py#L67)
 * [is_running](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/status.py#L128)
 * [is_paused](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/status.py#L135)
 * [get_run_time](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/status.py#L138)
 * [get_scan_time](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/status.py#L138)
 * [get_rpm](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/status.py#L157)

### target.py
 * [set_options](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/controllers/core_helpers/target.py#L122) which is used to configure the scan target

### knowledgebase.py
 * [get](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/data/kb/knowledge_base.py#L310)
 * [get_all_known_urls](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/data/kb/knowledge_base.py#L483)
 * [get_all_known_fuzzable_requests](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/data/kb/knowledge_base.py#L514)
 * [get_all_vulns](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/data/kb/knowledge_base.py#L119)
 * [get_all_infos](https://github.com/andresriancho/w3af/blob/feature/module/w3af/core/data/kb/knowledge_base.py#L125)