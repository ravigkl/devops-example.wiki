# Upgrade minikube with plenty of RAM. 

To do this:

Stop minikube with "**minikube stop**"

Delete your existing minikube with "**minikube delete**"

Remove any config files with "**rm -rf ~/.kube**" and "**rm -rf ~/.minikube**". Or, delete these folders using your file explorer. The folders are stored in your home directory, which under windows will be "c:\Users\<your username>"

Now restart minikube with "**minikube start --memory 4096**".

This will allocate 4Gb of RAM to minikube (I'm assuming you have enough host ram to support this) and should give a much more comfortable experience in the next few sections.