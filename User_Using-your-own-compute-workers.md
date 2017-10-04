In these instructions, we guide you step-by-step to create your own "compute worker", that is a server to which submissions of participants to your challenge will be sent to be executed (if you organize a challenge with code submission). First, we will explain to you how to create a virtual machine on AWS. Skip this step if you are using your on local server or other computational resources. Then we will explain how to hook up this server to a "queue". Finally, we will explain how to assign that queue to your competition.

## Setting up a server as compute worker
First you need to have access to a server connected to the Internet having an IP address and into which you can remote login via ssh. If you do not have one, you need to create one. We provide instructions for creating Ubuntu Virtual machines (VM):
- [Creating a Windows Azure Ubuntu VM](https://github.com/codalab/codalab-competitions/wiki/Test_Create-a-Windows-Azure-Ubuntu-Virtual-Machine)
- [Creating an AWS Ubuntu VM]()

## Creating an AWS instance
### Create an account on [AWS](http://aws.amazon.com) and log into the console. From there click "Launch Instance"

[[images/AWS1.png]]

### Choose an Amazon Machine Image. Ubuntu would work.

[[images/AWS2.png]]

### Choose a configuration. The default will work.

[[images/AWS3.png]]

### Review the instance and launch.

[[images/AWS4.png]]

### Select a key pair or create a new one (save the <key>.pem in a safe place or in you key ring).

[[images/AWS5.png]]

[Worker queues](Dev-Worker-Queues)

See also [the FAQ of See4c](https://competitions.see4c.eu/#learn_the_details-help) where docker usage is provided.