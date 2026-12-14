# Messages on the start page

The start page of the admin shows warnings in red. Fix them: they mean that the shop is not safe or not complete.

| Message | Cause and fix |
|---|---|
| Due to security reasons make your .env file readable but not writable for the web server! | The file `.env` is not readable for the web server, or it is writable. The file holds the database password. Set it so that the web server user can read, but not write: for example owner `root`, group `www-data`, mode `640`. After the setup, remove the write right. |
| The file source/config.inc.php (or cust_config.inc.php) is no longer read. | Since 2.0 the settings come from `.env` only. Copy your settings to `O3SHOP_CONF_*` variables (the file `.env.example` lists them) and delete the file. |
| Please delete directory: Setup! | The setup directory is still there after the installation. Delete it. |
| Please delete directory: updateApp! | Delete the directory. |
| System health check shows setup/server setup of this O3-Shop might be broken. | Open *Service*, *System health* and fix the items marked red. The check can be switched off under *Master Settings*, *Core Settings*, tab *Perform.*: *Enable system health messages at the start page*. |
| Warnings about modules and the Twig theme | A Twig theme is active, but an active module has no Twig templates. Or a Smarty child theme sits on a Twig parent. See the developer documentation. |

For a check on the command line, run `php o3 shop:doctor` ([details](../Operation/Doctor.md)). For monitoring from outside, use [`/health`](../Operation/Monitoring.md).
