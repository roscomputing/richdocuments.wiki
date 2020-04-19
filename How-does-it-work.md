1. You put office online url in office online section of settings
- app takes discovery xml from [your_root_url]/hosting/discovery 
  - we use only net-zone external (for now)
  - if net-zone external-https is present then we use it
  - else if nextcloud opened through http and external-http is present,
then external-http is used, in other scenarios you would get an error
2. When you click on supported file extension (they listed in discovery xml - ext) wopi app opens iframe with url corresponding to this file extension (ext - urlsrc) through POST that sends auth token
3. When you edit document in that iframe it is been processed fully in office online server and than sent back to the nextcloud at the same address where nextcloud is open in the user's browser (iframe parent window)

[[images/how_does_it_work.png]]