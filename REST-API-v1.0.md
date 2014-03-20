## Objective
The objective of this document is to define the REST API for w3af.

## The basic features
We're going to focus on delivering the most basic functionality: configure a scan, start, get status, pause, stop and read identified vulnerabilities. Any other features will be implemented in next versions.

## Method to be exposed via API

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