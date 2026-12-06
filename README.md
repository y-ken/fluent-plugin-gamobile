fluent-plugin-gamobile [![Test](https://github.com/y-ken/fluent-plugin-gamobile/actions/workflows/ci.yml/badge.svg)](https://github.com/y-ken/fluent-plugin-gamobile/actions/workflows/ci.yml)
=====================

> [!WARNING]
> This plugin no longer works. Please remove it from your Fluentd configuration.

## This plugin no longer works

This plugin sends each record as a hit to the Measurement Protocol of Universal Analytics (`http://www.google-analytics.com/r/collect`). Standard Universal Analytics properties stopped processing hits on July 1, 2023, and since July 1, 2024 no one, including the users of 360 properties, can access Universal Analytics ([Google Analytics 4 has replaced Universal Analytics](https://support.google.com/analytics/answer/11583528) in the Analytics Help). So the hits that this plugin sends are no longer processed.

## Why you should remove it from your configuration

The plugin still tries to send each record, so a configuration that keeps it has these problems:

- It sends the records one by one over plain HTTP, in the thread that emits them, and it has no timeout setting. When the endpoint accepts the connection but does not answer, each record blocks the input for about 120 seconds (the 60-second read timeout of Net::HTTP, and one retry of the GET).
- When `host` of a record is a host name, not an IP address, the first three labels of it are sent to Google as the IP address of the user, such as `uip=alice-pc.corp.example.0` for `alice-pc.corp.example.com`.
- When `host` has non-ASCII characters, the URL cannot be built, and the whole URL, with the path, the referer and the visitor ID, is written to the error log, even with `development no`.
- `development yes` only adds log lines. It does not stop sending.
- The latest gem on RubyGems.org, 0.3.0 (2016), depends on `activesupport ~> 3.0.0`.

## Alternatives

- To analyze the access of crawlers or of an API, send the access logs to a log store, such as BigQuery or Elasticsearch / OpenSearch, with its Fluentd output plugin, and analyze them there.
- Google Analytics 4 has its own [Measurement Protocol](https://developers.google.com/analytics/devguides/collection/protocol/ga4). It is a different API, and this plugin does not support it.

The rest of this README describes the plugin as it was.

## Component
Fluentd Output plugin to send access report with "Google Analytics for mobile".

## Installation

### native gem
`````
gem install fluent-plugin-gamobile
`````

### td-agent gem
`````
/usr/lib64/fluent/ruby/bin/fluent-gem install fluent-plugin-gamobile
`````

## Configuration

### Sample
Please setup "gem install fluent-plugin-rewrite-tag-filter" before trying this sample.
`````
<source>
  type tail
  path /var/log/httpd/access_log
  format apache2
  tag td.apache.access
  pos_file /var/log/td-agent/apache_access.pos
</source>

<match td.apache.access>
  type copy
  <store>
    type rewrite_tag_filter
    rewriterule1 agent (spider|bot|crawler|\+http\:) apache.access.robot
  </store>
</match>

<match apache.access.robot>
  type gamobile
  ga_account       MO-12345678-1
  # toggle logger mode
  development      yes           # Optional (default: no)
  # set UserVar from record
  set_var          agent         # Optional
  # treat same user these keys are same.
  unique_ident_key host,agent  # Optional
  # mapping internal name with record
  map_dh           domain
  map_remoteaddr   host
  map_dp           path
  map_referer      referer
  map_useragent    agent
</match>
`````

## Use Case
* track crawler access activity
* track internal api access activity

## Backend Service
http://www.google.com/intl/ja/analytics/
https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters?hl=ja

## TODO
patches welcome!

## Copyright
Copyright © 2012- Kentaro Yoshida (@yoshi_ken)

## License
Apache License, Version 2.0
