* Edit ```.bash_profile``` to drop interactive shell check
* Add an env var with secret_key_base
* Edit ```app/config/puma.rb``` 

```
#!/usr/bin/env puma                                                             
                                                                                
environment "staging"                                                           
                                                                                
directory "/var/www/app/current"                                                
bind "unix:///tmp/puma.sock"                                                    
                                                                                
stdout_redirect "/var/www/logs/puma.out", "/var/www/logs/puma.err", true
```

* Edit ```/etc/service/puma/run```

```
cd "/var/www/app/current"
```
