# **Git locally**
## Introduction to Branching 
  
Comanda **$ git log --oneline**  
![Selecció_048](https://user-images.githubusercontent.com/71662908/95471923-ba3eac00-0982-11eb-8ff4-b77897a7ec20.png)
  
Comanda **$ git branch devel**  
![image](https://user-images.githubusercontent.com/71662908/95472049-da6e6b00-0982-11eb-997b-7d94338f0793.png)

Comanda **$ git log --oneline --decorate**  
![Selecció_050](https://user-images.githubusercontent.com/71662908/95472512-6ed8cd80-0983-11eb-9c91-11569531e114.png)

Comanda **$ git checkout devel**  
![Selecció_051](https://user-images.githubusercontent.com/71662908/95472842-c8d99300-0983-11eb-9e59-8b66b957a1ff.png)

Comanda **$ git log --oneline --decorate**  
![Selecció_052](https://user-images.githubusercontent.com/71662908/95472908-dabb3600-0983-11eb-9c5b-fe9c6165ab68.png)


## Merging branches  

Crean canvis a la branca _devel_  
**$ gedit TestBranch.txt**  
**$ git add TestBranch.txt**  
**$ git commit -m "Test Branca Devel"**  

Comanda **$ git log --oneline --decorate**  
![image](https://user-images.githubusercontent.com/71662908/95473883-d3485c80-0984-11eb-8340-c28bb4328646.png)  
  
Comanda **$ git checkout master**  
![Selecció_055](https://user-images.githubusercontent.com/71662908/95474433-5f5a8400-0985-11eb-98b4-a5452915402b.png)
  
Comanda **$ git merge devel**  
![Selecció_054](https://user-images.githubusercontent.com/71662908/95474438-61244780-0985-11eb-854d-a940befb55dd.png)
  
Comanda **$ git branch -d devel**  
![image](https://user-images.githubusercontent.com/71662908/95474614-9b8de480-0985-11eb-9526-0d9e64412c9a.png)
  
Comanda **$ git log --all --decorate --oneline --graph**
![image](https://user-images.githubusercontent.com/71662908/95474636-a2b4f280-0985-11eb-81ac-2a725a754468.png)  
  

## Branch Management  
Comanda per mostrar les branques locals **$ git branch**  
![image](https://user-images.githubusercontent.com/71662908/95477190-5d45f480-0988-11eb-83d4-a18cfd4be60f.png)

Comanda per mostrar les branques locals amb el ultim commit **$ git branch -v**  
![image](https://user-images.githubusercontent.com/71662908/95477241-6b941080-0988-11eb-971b-eaceb879b7fc.png)

> Branca fusionada  

Comanda per llistat l'estat de les branques **$ git branch --merged**  
![image](https://user-images.githubusercontent.com/71662908/95477314-7f3f7700-0988-11eb-97cd-41645bb4f886.png)

> Branca no fusionada  

Comanda **$ git checkout -b new_branch**  
![Selecció_062](https://user-images.githubusercontent.com/71662908/95477724-ef4dfd00-0988-11eb-83cb-f5bfa87368e2.png)

**$ gedit TestBranch.txt**  
**$ git add TestBranch.txt**  
**$ git commid -m "test per mostrar una branca no fusionada"**  

Comanda **$ git checkout master**  
![Selecció_061](https://user-images.githubusercontent.com/71662908/95477733-f1b05700-0988-11eb-8a41-72c2f539e7e0.png)

Comanda **$ git branch --no-merged**  
![Selecció_063](https://user-images.githubusercontent.com/71662908/95477739-f37a1a80-0988-11eb-8aba-2585d429c4f7.png)

Eliminant branques no fusionades  

Comanda **$ git branch -d new_branch**  
![Selecció_064](https://user-images.githubusercontent.com/71662908/95477914-29b79a00-0989-11eb-833c-f7dbc495139f.png)

Comanda **$ git branch -D new_branch**  
![Selecció_065](https://user-images.githubusercontent.com/71662908/95477921-2b815d80-0989-11eb-9bbc-92844f1d12fa.png)


## Inspecting Changes  
  
Comanda **$ git log --oneline**  
![image](https://user-images.githubusercontent.com/71662908/95478957-7ea7e000-098a-11eb-85cb-9432fb61b658.png)

Modifiquen fitxer i visualitzem canvis amb la comanda **$ git diff Fitxer_1.txt**  
![image](https://user-images.githubusercontent.com/71662908/95479782-70a68f00-098b-11eb-8461-ce209d651d33.png)

Comanda per comparar commits **$ git diff old_hash..new_hash**  
![image](https://user-images.githubusercontent.com/71662908/95481971-ea3f7c80-098d-11eb-8236-0fe9be7c534c.png)

Comanda per visualitzar els commits **$ git show hash / git show hash Fitxer_1.txt**  
![image](https://user-images.githubusercontent.com/71662908/95482130-13600d00-098e-11eb-9d3b-1110ad1ebab6.png)


> Working with Older Versions of the Repositories  


