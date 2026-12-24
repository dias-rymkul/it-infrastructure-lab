# Zabbix monitoring with Telegram alerts

Zabbix collects data from a computer through a small program called an agent. When a value crosses a limit, a trigger fires and Zabbix sends a message.

The commands below are for Zabbix 7.0 LTS on Ubuntu 24.04 with MySQL and Apache. For another system, get the right commands from the [Zabbix download page](https://www.zabbix.com/download).

## 1. Install the server

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest+ubuntu24.04_all.deb
sudo apt update
sudo apt install mysql-server zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```

Create the database. Replace `CHANGE_ME` with your own password.

```bash
sudo mysql
```

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
EXIT;
```

Load the tables, then turn the temporary setting off. The import can take a few minutes.

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 0;"
```

Set `DBPassword=` in `/etc/zabbix/zabbix_server.conf` to the same password and start everything:

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

Open `http://<server address>/zabbix` and finish the setup. The first login is `Admin` with the password `zabbix`. Change that password straight away.

## 2. Add a Windows computer

1. Install the Zabbix agent on the Windows PC. During setup, enter the address of the Zabbix server and a host name.
2. Allow incoming TCP port 10050 in Windows Firewall, only from the Zabbix server.
3. In Zabbix, go to **Data collection > Hosts > Create host**. Add the PC's address as an agent interface and link the template **Windows by Zabbix agent**.

The template already includes graphs and triggers for processor, memory and disk use. After a few minutes the **ZBX** label next to the host turns green.

## 3. Connect Telegram

1. In Telegram, message `@BotFather`, send `/newbot` and save the token. Anyone with the token can control the bot, so never put it in a repository.
2. Send `/start` to your new bot. A bot cannot write to you first.
3. Send `/getid` to `@myidbot` to get your chat ID.
4. In Zabbix, go to **Alerts > Media types**, open **Telegram**, paste the token into `api_token` and enable the media type.
5. Go to **Users > Users**, open your user and add Telegram on the **Media** tab. Put the chat ID in **Send to**.
6. Go to **Alerts > Actions > Trigger actions** and enable **Report problems to Zabbix administrators**. Your user must be in the Zabbix administrators group.

## 4. Test it

First press **Test** next to Telegram in **Alerts > Media types**. This checks the bot and the chat ID.

Then check the whole chain. On the Windows host, set the macro `{$CPU.UTIL.CRIT}` to a very low number such as `1` and wait. The trigger should fire within about ten minutes and the message should arrive in Telegram. Remove the macro afterwards.

## If something does not work

| Problem | What to check |
| --- | --- |
| "Zabbix server is not running" in the web page | Run `sudo systemctl status zabbix-server` and read `/var/log/zabbix/zabbix_server.log`. A wrong `DBPassword` is a common cause. |
| The ZBX label is red | The agent service, port 10050 in the firewall, and the server address in the agent's configuration file |
| Telegram says "chat not found" | Send `/start` to the bot and check the chat ID |
| The test message works but real alerts do not | The trigger action is enabled, and the user is in the group that receives it |
| The virtual machine has no network | The machine is connected to the external switch, and it has an address, a gateway and DNS |
