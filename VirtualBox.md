This page details how to run Rancher server and 2 agents on VMs created via Oracle VirtualBox.  

## Prerequisites
* Install VirtualBox, if you haven't done so already.  
    *In case your host is running Windows 10 Pro + Hyper-V, please remove this hypervisor before running any VirtualBox VMs!* 
* Have the ability of accessing a machine using SSH
  * On Windows, you can use Git Bash, which is included in [Git for Windows](https://git-scm.com/download/win)
## VirtualBox Virtual Machines
<table>
   <thead>
    <tr>
     <th>#</th>
     <th>VM Name</th>
     <th>Role</th>
     <th>OS</th>
     <th>CPU Cores</th>
     <th>RAM (MB)</th>
     <th>Disk (GB)</th>
     <th>Comments</th>
    </tr>
   </thead>
   <tbody>
      <tr>
       <td>1</td>
       <td>rs</td>
       <td>Rancher server</td>
       <td rowspan="3">CoreOS</td>
       <td rowspan="3">2</td>
       <td>1024</td>
       <td>10</td>
       <td rowspan="3">
         <ul>
           <li>VirtualBox → VM Settings → Network → Adapter 1: NAT</li>
           <li>VirtualBox → VM Settings → Network → Adapter 2: Bridges Adapter</li>
          </ul>
        </td>
      </tr>
      <tr>
       <td>2</td>
       <td>ra1</td>
       <td>Rancher agent</td>
       <td>2048</td>
       <td>20</td>
      </tr>
      <tr>
       <td>3</td>
       <td>ra2</td>
       <td>Rancher agent</td>
       <td>2048</td>
       <td>20</td>
      </tr>
   </tbody>
</table
