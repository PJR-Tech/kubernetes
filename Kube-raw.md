
Kubernetes custom-roles Template
------------------------------


Fullstack

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/cluster-role/fullstack/frontend.yml
kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/cluster-role/fullstack/backend.yml
kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/cluster-role/fullstack/qa.yml


Data

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/cluster-role/data/data-science.yml


Infrastructure


kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/cluster-role/infrastructure/devops.yml



Kubernetes cluster-role-binding Template
----------------------------------------

fullstack

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/cluster-role-binding/fullstack/frontend.yml

Infrastructure

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/cluster-role-binding/infrastructure/devops.yml



Kubernetes role Template
----------------------------------------
Data:

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/role/data/data-science.yml -n sloopstash-stg-aia

fullstack:

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/role/fullstack/backend.yml -n sloopstash-stg-aia
kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/role/fullstack/frontend.yml -n sloopstash-stg-aia
kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/role/fullstack/qa.yml -n sloopstash-stg-aia


infrastructure

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/role/infrastructure/devops.yml -n sloopstash-stg-aia

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/role/infrastructure/noc.yml -n sloopstash-stg-aia


Kubernetes role-binding Template
----------------------------------------

infrastructure:

kubectl apply -f https://raw.githubusercontent.com/PJR-Tech/kubernetes/refs/heads/main/role-binding/infrastructure/devops.yml -n sloopstash-stg-aia