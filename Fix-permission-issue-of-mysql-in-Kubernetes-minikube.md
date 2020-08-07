 # mysql deployment failed in minikube mysql example failed: mysqld: Can't read dir of '/etc/mysql/conf.d/' (Errcode: 13 - Permission denied) 

 After disabling apparmor for mysqld using following commands on ubuntu mysql is deployed on minikube [ ubuntu environment ]

`sudo ln -s /etc/apparmor.d/usr.sbin.mysqld /etc/apparmor.d/disable/`

`sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.mysqld`

it is "dangerous" but for anyone who would like to solve it for dev machines:

sudo ln -s /etc/apparmor.d/usr.sbin.mysqld /etc/apparmor.d/disable/

sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.mysqld

---
It's been a while, but for people who ends up here and don't want to disable AppArmor on their host, it's probably better to load AppArmor profile unconfined instead or any custom policy1:

docker run ... --security-opt apparmor=unconfined yourimage


[Reference](https://minikube.sigs.k8s.io/docs/drivers/docker/#troubleshooting): 