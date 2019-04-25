## Architecture diagram 
Refer [Home](https://github.com/airavata-courses/MayDay/wiki)

## Task Accomplished
* Google OAuth (OpenID Connect for authentication) -As part of [Milestone 1](https://github.com/airavata-courses/MayDay/wiki/Milestone-1)
* Blue - Green Deployment using HAProxy on IU and TACC
* CI/CD for Blue - Green Deployment
## Details 

### Blue - Green deployment setup on Kubernetes
For the Blue-Green deployment setup, we created 2 kubernetes clusters, one on IU (Blue) and another on TACC (Green) data centers and ensured that one of them is ahead of the other for every release version. If there is an issue in the green version then the traffic will be routed to the blue deployment.

**IU Kubernetes Master (Blue)**: 149.165.156.182

[Kubernetes Blue Dashboard](https://149.165.156.182:31895/#!/login)

To login, select token option and paste the following:

`eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubmFtZSI6ImRhc2hib2FyZC10b2tlbi1rNWs3ciIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJkYXNoYm9hcmQiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiJiMDAzMmQwNy00ZjkwLTExZTktOTQwZC1mYTE2M2UzZDgyYjciLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6ZGVmYXVsdDpkYXNoYm9hcmQifQ.jxfW9Ck6HxJhxteDCAgr8f36oC110P6uPIlZ4H1pMOS_B-uznC2tW20psRngMUZfHBmO2307KSmKJVnOvPiaMZB7KYlKqVHqvle-grXq-kCqpiJzGKrMENJa02HDhk4eBmzPPfirCXWgLTC-uVP0axPPRv7K0djxfyCHxOfVE5mf3nUoDJcObsy2hQxjpsvfEeLjkCJmLU4B7Doprcv4gz76eUyChztCuKOAsohe-KTdoj5NCqc_7n-QdqQ26OkeJr5_z9RkQ727Ty9UzsjGBT5-a_IFVFbnL2GWwXqm102yJFIyCmc0mNLTkDq_lxvBhVE-wIOZpjah9l3LQfkhvg`

**TACC Kubernetes Master (Green)**: 129.114.16.140

[Kubernetes Green Dashboard](https://129.114.16.140:31368/#!/login)

To log in, select the token option and paste the following:
`eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubmFtZSI6ImRhc2hib2FyZC10b2tlbi04Mm01ZyIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJkYXNoYm9hcmQiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiIyMGFmYzkzYy01ZmI0LTExZTktYWE5My1mYTE2M2U2ODQyZmQiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6ZGVmYXVsdDpkYXNoYm9hcmQifQ.bFclLfF_yMGiGjzvHs2kL-3tvPdXTgaP9LbvFpXxxyYMLw45Aycu49UgoisWeb7mxetXGGa8RaG-XRhg40YDAkI7A1gBtX8DY3HfDKI2YI68ZCH0Nvob4U5Wzn7Q1mIQuQgl90F09wm20HRUw894nqkCp8SA5HVfdDW8sMCIQ3YCV96W0kqmkyu8MlPr6DyLBGxSc5n3KS8kamcQcX_w1Wk4tIUXwqu_ukH02gELaThoQQdfOkleOXe-Dr_e7293kFIn1daU_qB13xvbp1C_qKWOM1VfZQqCve07ouSpeZo2nwaRcBvVrNIQSoJonDMqf-uBfkWfM4Jl1tPE_pP_jw`

### HAProxy Setup
We have 4 HAProxy frontend setup and each frontend points to 1 HAProxy Backend, which in turn points to 2 server addresses (IU and TACC).

**HAProxy Dashboard URL**: http://149.165.170.250:8181

**Sanjeevni Front End URL**: http://js-170-250.jetstream-cloud.org:8080/home

#### Following is the haproxy.cfg file.
 ```
global
        maxconn 50000
        log /dev/log local0
        chroot /var/lib/haproxy
        #stats socket /run/haproxy/admin.sock mode 660 level admin
        user haproxy
        group haproxy

defaults
        timeout connect 10s
        timeout client 30s
        timeout server 30s
        log global
        mode http
        option httplog
        maxconn 3000

frontend rhino-fe
        bind *:8080
        use_backend rhino-be


backend rhino-be
        balance roundrobin
        option tcp-check
        server rhino-blue-server 149.165.156.182:30006 check
        server rhino-green-server 129.114.16.140:30006 check backup

frontend purple-fe
        bind *:8081
        use_backend purple-be

backend purple-be
        balance roundrobin
        option tcp-check
        server purple-blue-server 149.165.156.182:30009 check
        server purple-green-server 129.114.16.140:30009 check backup

frontend blue-fe
        bind *:8082
        use_backend blue-be

backend blue-be
        balance roundrobin
        option tcp-check
        server blue-blue-server 149.165.156.182:30008 check
        server blue-green-server 129.114.16.140:30008 check backup

frontend red-fe
        bind *:8083
        use_backend red-be

backend red-be
        balance roundrobin
        option tcp-check
        server red-blue-server 149.165.156.182:30007 check
        server red-green-server 129.114.16.140:30007 check backup

listen stats
        bind *:8181
        stats enable
        stats uri /
        stats hide-version
        #stats auth someuser:password

``` 
### CD/CI to build & deploy Blue, Green Branches for each microservice
We have Jenkins Pipelines for blue and green deployment which builds and deploys the new code on the server for every microservice.

**Jenkins**: http://149.165.156.79:8080 

`jenkins_restricted/jenkins_restricted`

**Jenkins Pipeline URL for Green**: http://149.165.156.79:8080/job/kuberenetes_deployer_green/

**Jenkins Pipeline URL for Blue**: http://149.165.156.79:8080/job/kubernetes_deployer/

### Google OAuth (Open ID Connect for Authentication)
We implemented Google OAuth as part of the requirement for Authentication such that user can log in using their Gmail Accounts to login to the website. We are displaying the username and User Profile image on our homepage using Google account details.

**Test URL**: http://js-170-250.jetstream-cloud.org:8080/

## Improvement from Milestone 3
* Enhanced project's Availability and Scalability.
* Modified UI to make it more understandable and user-friendly. 

## Challenges faced
* Setting up HAProxy and creating a setup such that Blue maintains the previous version of Green needed was complicated and needed in-depth research.



