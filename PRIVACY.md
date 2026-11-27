# CoreDNS on TOS privacy policy

The NAS administrator operates CoreDNS and controls its configuration, clients, logs and backups.

## Processing and storage

CoreDNS processes DNS queries, including domain names and requested record types, to return records according to the Corefile. The Docker volume contains the Corefile and any local data added by the administrator. Docker logs can contain service and error details. The sample configuration does not enable routine query logging.

## Sharing and external services

The sample answers local DNS queries on the NAS loopback interface. Configured forwarding plugins can send DNS data to the upstream resolvers the administrator selects. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

The NAS administrator manages configuration, record changes, access, backup and log retention. Review the app volume and TOS uninstall choices before removing stored configuration. Leave private domains and query details out of public packaging reports.
