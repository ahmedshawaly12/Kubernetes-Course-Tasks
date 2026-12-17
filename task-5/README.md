# Task 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD
 
GitOps repository: [webapp-gitops](https://github.com/ahmedshawaly12/webapp-gitops)


## 1. Starting point: task3 deployed by Argo CD
 

 
![App on task3](imgs/1.png)
![API info task3](imgs/2.png)
 
## 2. Release task5 through Git
 

 
 
The version moves from task3 to task5.
 
![Loop before release](imgs/3.png)
![Loop during release](imgs/4.png)
 
## 3. Roll back with git revert
 

 
![Version back to task3](imgs/5.png)
![Sync result](imgs/6.png)
![Rollback in progress](imgs/7.png)
![Synced and Healthy](imgs/8.png)
 
## 4. Self-heal
 
A manual scale to 5 replicas is reverted to 2.
 

 
![Self-heal](imgs/9.png)
 
## 5. Drain a node
 

 
Both app Pods end up running on other nodes.
 
![Drain](imgs/10.png)
![Pods after drain](imgs/11.png)
 
## Final state
 
![Application tree](imgs/12.png)
![Argo CD application](imgs/13.png)
 