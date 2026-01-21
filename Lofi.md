https://tryhackme.com/room/lofi

Tags: #Ctf #writeups #LFI

Começando com o basico scan no nmap.

	nmap -A -oN nmap_lofi.txt <IP_maquina> 

- -A: scan onde habilita detecção de OS, da versão e traceroute
- oN nmap_lofi.txt: comando para salvar em .txt o scan

![[Pasted image 20260120234947.png]]

2 ports abertas sendo eles:

- 22 : ssh
- 80: http
Sabendo que a port 80 esta aberta significa que há um site acessível 

![[Captura de tela 2026-01-21 001504.png]]

Um simples site 

Acessando os links em " Discography", é possível notar na URL "?page=", com isso dando a oportunidade de fazer LFI(Local File Inclusion), que consiste a incluir ou ter acesso a arquivos no servidor do site, pois nessa parte da URL "?page=" esta sem validação ou não esta filtrada corretamente, por exemplo;

http://IP_MAQUINA/?page=../../../etc/passwd

![[Pasted image 20260121004248.png]]

Sendo assim podendo ter acesso a flag:

![[Pasted image 20260121004513.png]]
