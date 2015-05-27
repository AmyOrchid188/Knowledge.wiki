#1. If use git push with key has issues:

## Could not add key to ssh agent
Solution:
Try to run 

`eval 'ssh-agent``

to start the ssh agent

If you see message like following, that means agent is ok

$ eval `ssh-agent`

`Agent pid 2464`

2. Then run 
ssh-add ~/.ssh/your-key

It will add successfully.