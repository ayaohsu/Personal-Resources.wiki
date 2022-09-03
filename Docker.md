## Introduction

Container: A way to package application with all the necessary dependencies and configuration
- Self-Contained  
- Portability  

Public Repo (docker hub): This contains the official and unofficial images of applications/tools you can use  

Problems that containers solve:  
- Developers need to install apps and set up configurations themselves  

Docker contains layers of components of an image. When you upgrade a version, only different layers are downloaded.  

### Docker Image vs Docker Container  
Image is the actual package. It is the app + services + scripts + config. It is an artifact that can be moved around.   
Container is the actual process/environment when the application starts. When it starts, a container environment is created.  
Basically it is running vs not-running.  

### Container vs Virtual Machine
They are both virtualization tools.  
Containers virtualize the application layer, while VM virtualizes the kernal layer.  