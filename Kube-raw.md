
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