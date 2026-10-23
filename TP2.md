# TP2-reconnaissance-reseau 

auteur : Rayan Kinet

## Mission 1 

### 1a — Qui répond ?

<img width="843" height="132" alt="image" src="https://github.com/user-attachments/assets/7494f6f4-46e4-4be1-955c-e821beb4964a" />
<img width="670" height="582" alt="image" src="https://github.com/user-attachments/assets/0479eb6b-57b6-42ee-92d4-75ab566ac4f7" />


### 1b — Quels ports, quels services ?

```
nmap -sV -oN ~/tp2-traces/scan-dmz.txt 172.21.0.10,11,13,14
nmap -sV -oN ~/tp2-traces/scan-lan.txt 172.22.0.12,13,14
```

<img width="802" height="532" alt="image" src="https://github.com/user-attachments/assets/bfa4f01d-b203-4f9d-bee9-33829e56d0f0" />

<img width="910" height="430" alt="image" src="https://github.com/user-attachments/assets/0fac7c15-02ed-4fd2-b9b5-db1e57ef2677" />

Complétez le scan avec le port Redis du labo, parfois absent de cette sélection :

```
nmap -sV -p6379 -oN ~/tp2-traces/scan-redis.txt 172.21.0.13
``` 
<img width="771" height="212" alt="image" src="https://github.com/user-attachments/assets/83dd3c0a-851e-40c6-b262-f0125e266294" />


SNMP utilise UDP. Comparez le scan TCP et celui-ci sur la cible correspondante :
 
```
sudo nmap -sU -sV -p161 172.22.0.14

```
<img width="837" height="217" alt="image" src="https://github.com/user-attachments/assets/a26fef81-4c2b-4484-ab98-da8c67fdd7f5" />


### 1c - Comparer deux façons de scanner

Sur la même cible et les mêmes ports, comparez SYN et TCP connect :

```
sudo nmap -sS -p22,80 172.21.0.11
nmap -sT -p22,80 172.21.0.11
```

<img width="816" height="385" alt="image" src="https://github.com/user-attachments/assets/82777c51-6855-47dc-b604-8195fdd597d3" />

### 1d — Un script pour une question précise

```
nmap -sC 172.21.0.10,11
nmap -p6379 --script redis-info 172.21.0.13
```

<img width="800" height="627" alt="image" src="https://github.com/user-attachments/assets/745df127-4860-4e4b-8e36-a056453569be" />

<img width="738" height="468" alt="image" src="https://github.com/user-attachments/assets/91205be4-9795-46f7-ae92-7bc4edee37bb" />

