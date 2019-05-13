## Virtualization  
A virtual machine (VM) is an operating system or application environment that is installed on software, which imitates dedicated hardware. The end user has the same experience on a virtual machine as they would have on dedicated hardware.
## Hypervisor
A hypervisor is a **hardware virtualization technique** that allows multiple guest operating systems (OS) to run on a single host system at the same time. For example : VirtualBox.
## Why do we need VMs 
Suppose the hardware is having 64 GB RAM, but the micro services/app we are using 24 GB RAM in total. Than the rest of the 40 GB is of no use, thus by configuring VM over a host server we can design our system as per our requirement and freeing the unused space and memory.

Multiple OS environments can exist simultaneously on the same machine, isolated from each other.

Virtual machine can offer an instruction set architecture that differs from real computer.
## Limitation of Virtualization 
It wastes precious server memory, which limits the number of VMs that each server can support.

If we have allocated certain amount of memory/space while designing VM and if we are not using than the allocated space cannot be used by other VMs of same host server.
## Why do we need DOCKER?
Docker is a process that allows you to build, run, test, and deploy distributed applications that are based on Linux containers. To overcome the limitation of virtualization, we use docker with concept of containerization.

## Containerization 
This approach reduces wasted resources because each container only holds the application and related binaries or libraries. Containers use the same host operating system (OS) repeatedly, instead of installing (and paying to license) an OS for each guest VM.
## Container
A standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another.
Running instance of docker image.
**Containers follow process level isolation, thus less secure comparative to VMs.**

## Docker Engine
Docker Engine enables containerized applications to run anywhere consistently on any infrastructure, solving “dependency hell” for developers and operations teams, and eliminating the “it works on my laptop!” problem.

## Docker Hub 
Docker Hub is a cloud-based registry service which allows you to link to code repositories, build your images and test them, stores manually pushed images, and links to Docker Cloud so you can deploy images to your hosts.
**LXC = **linux container technology to run multiple linux on one host, etc.

## Docker Compose
It define applications using multiple docker container.

## Docker image 
A Docker image is a file you have created to run a specific service or program in a particular OS.

Container images stored in repositories on Docker Hub feature tags, which categorize the images under relevant headings. If the images do not carry tags, **:latest** is used by default.

Images can also be pulled from Docker Hub as **digests**, which are immutable versions of an image that may not be the latest version. Pulling a digest ensures that the image in use is always the same. A digest name is used in place of a tag name in the **docker pull** command. **Using image digests disallows Docker to pull any updates to the image, such as security improvements**; any desired updates must be changed directly in the digest.

## Webhooks 
Docker Hub provides users with a webhook feature. Webhooks are automated HTTP call-back’s triggered by user-designated events. Docker Hub repository owners can use webhooks to notify any person, application or service that uses the respective images. Webhooks are also capable of functioning in cascading chains. 

For example, a user uploads a new container image, which triggers a testing application or tool to run its test; if the test is successful, completion will trigger container deployment; the successful container deployment triggers a final webhook to log the changes in a separate tool.

## Container Orchestration
Container orchestration is all about managing the life cycles of containers, especially in large, dynamic environments. Software teams use container orchestration to control and automate many tasks:

* Provisioning and deployment of containers
* Redundancy and availability of containers
* Scaling up or removing containers to spread application load evenly across host infrastructure
* Movement of containers from one host to another if there is a shortage of resources in a host, or if a host dies
* Allocation of resources between containers
* External exposure of services running in a container with the outside world
* Load balancing of service discovery between containers
* Health monitoring of containers and hosts
* Configuration of an application in relation to the containers running it


