Must have services on the machine:
* [OK] HostAPd
* [OK] DNSmasq
* [OK] Webserver
* [OK] FTP/SFTP (explain the cleartext part of the protocol)
* [OK] SharingIsCaring 
* [OK] IRC
* [OK] Jabber
* [OK] TextPads
* [OK] Open-Source Pastebin Software 
* [OK] SSH
* [TODO] Doodle-like scheduling

Nice to have:
* [OK] Email
* [OK] Keyserver
* [OK] Wiki
* [OK] IRC<>IM Gateway
* [OK] VoIP Server
* [TODO] Self Service Portal
* [TODO] BitTorrent
* [TODO] Discover
* [TODO] SMB?
* [TODO] OpenSlides 
* [TODO] rsync + pyinotify
* [TODO] dc++

# Self Service Software
Use a database to manage logins for all services, maybe local accounts are already sufficient. 
* http://en.wikipedia.org/wiki/Self-service_software

# FTP
* vsftpd: http://vsftpd.beasts.org

# IRC
* http://en.wikipedia.org/wiki/Comparison_of_Internet_Relay_Chat_daemons
* ngIRCd: http://ngircd.barton.de

# Jabber
* Prosody: http://Prosody.im

# Open-Source Pastebin Software 
* Haste-Server:  https://github.com/seejohnrun/haste-server

# TextPads
* EtherPad-Lite:  https://github.com/ether/etherpad-lite

# Discover
* http://de.wikipedia.org/wiki/Avahi_(Software)
* avahi: http://www.avahi.org

# Webserver
* nginx: http://nginx.org/

# Wiki
* IkiWiki: http://ikiwiki.info/

# PGP/GPG Keyserver
* Synchronizing OpenPGP Key Server: https://bitbucket.org/skskeyserver/sks-keyserver/wiki/Home

# Stack / Containers
* Docker (probably not enough filestorage and computing power)

# IRC<>IM Gateway
* BitlBee: http://www.bitlbee.org/

# VoIP server
* GNU SIP Witch:  https://www.gnu.org/software/sipwitch/

# Email
* Exim:
* Dovecot:

# FileSharing
* sharingiscaring: https://github.com/c3d2/sharingiscaring 
* https://github.com/astro/sharing2
* https://transfer.sh/ "Command-line file sharing"

Now you can just upload and download files without complexity from your shell or browser. Just upload the file using by dropping it to this page, curl or any other command using PUT or POST to our server. We'll return a shareable url, which will expire within 2 weeks. A really nice and easy way to share files. The source is at https://github.com/dutchcoders/transfer.sh and MIT licensed (https://github.com/dutchcoders/transfer.sh/blob/master/LICENSE).

# BitTorrent
index + tracker, DC+ Hub?

# Packaging
* Debian packets
* ansible
* shell scripts