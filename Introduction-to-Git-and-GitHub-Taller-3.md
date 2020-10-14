# **Repositoris Remots**  
## Introducció    
Els repositoris remots són versions del vostre projecte que no estan activades.  
Els repositoris solen incloure:  
* El Historial.  
* Les branques remotes.  

S'utilitzen per crear backups del treball i col·laboracions.  

## Crean Repositori Remot per git_cheatsheet  

![](https://user-images.githubusercontent.com/71662908/95612210-5213c700-0a63-11eb-81df-b01f2d5db293.png)

![](https://user-images.githubusercontent.com/71662908/95612250-65bf2d80-0a63-11eb-9d18-dcfb9344fb32.png)

![](https://user-images.githubusercontent.com/71662908/95612255-68218780-0a63-11eb-883f-ceb9916ddba0.png)

Afegim el link remot al nostre repositori local.  

![](https://user-images.githubusercontent.com/71662908/95612260-69eb4b00-0a63-11eb-8e4f-b18039b890ca.png)

![](https://user-images.githubusercontent.com/71662908/95612264-6bb50e80-0a63-11eb-85ee-aafe0094dc29.png)

Pugem el nostre repositori al GitHub.  

![](https://user-images.githubusercontent.com/71662908/95612268-6e176880-0a63-11eb-9c95-15af30f23ba2.png)

## Treballant amb Repositoris Remots   

Introduint els canvis al comandament a distancia   

Comprovem amb la comanda **$ git status**  
![](https://user-images.githubusercontent.com/71662908/95994747-f6658700-0e30-11eb-928f-82ddfdd92e30.png)

Pugem amb la comanda **$ git push origin master**  
![](https://user-images.githubusercontent.com/71662908/95995079-53f9d380-0e31-11eb-9caa-6531fc7240bc.png)

Actualitzem la copia local de la branca remota amb la comanda **$ git fetch origin**  
![](https://user-images.githubusercontent.com/71662908/95995162-6d9b1b00-0e31-11eb-9755-72b7d110b8b5.png)

Comprovem si hi ha hagut algun canvi **$ git status**  
![](https://user-images.githubusercontent.com/71662908/95995190-755abf80-0e31-11eb-98b5-39d5029b819c.png)

Observen si hi ha algun canvi amb la comanda **$ git diff origin/master**  
![](https://user-images.githubusercontent.com/71662908/95995270-8dcada00-0e31-11eb-83b1-c524c0137633.png)

Fusionem la branca remota amb la local amb la comanda **$ git merge origin/master**  
![](https://user-images.githubusercontent.com/71662908/95995330-a1764080-0e31-11eb-8879-943ca49e3991.png)

Mostrem els repositoris remots amb **$ git remote -v**  
![](https://user-images.githubusercontent.com/71662908/95995368-afc45c80-0e31-11eb-9ef2-4a4c75669a8a.png)

 


