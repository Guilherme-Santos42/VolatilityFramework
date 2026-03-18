# VolatilityFramework
Aqui eu utilizo o aplicativo volatility no windows, com o fim de realizar uma analise forense


Investigação de processos:
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.pslist
<img width="921" height="534" alt="image" src="https://github.com/user-attachments/assets/07e3a84a-c328-4fcc-bb11-e3080dac7c86" />
•  windows.psscan: Localiza processos que já foram encerrados ou que foram ocultados por Rootkits (que o pslist normal não veria).
•  windows.pstree: Mostra a hierarquia (quem é pai de quem). É excelente para ver se um processo legítimo (como o lsass.exe) foi lançado por um pai estranho.
•  windows.cmdline: Essencial. Mostra exatamente o comando que lançou o processo (ex: scripts do PowerShell ou parâmetros de um malware).

PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.cmdline
 <img width="921" height="610" alt="image" src="https://github.com/user-attachments/assets/8b929a90-b1f0-425f-8c72-98a999194784" />


Atividade de Rede ( Mostra conexões TCP/UDP ativas, portas abertas e até conexões que já foram fechadas. É aqui que você descobre o IP do invasor (C2 - Command & Control).)
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.netscan
<img width="921" height="217" alt="image" src="https://github.com/user-attachments/assets/364ae3a0-ee99-4ccf-9fe0-2f2a1f6e9c19" />

 
Detecção de Malware (Caça Ativa) ( Procura por porções de memória com permissões suspeitas)
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.malfind
<img width="921" height="473" alt="image" src="https://github.com/user-attachments/assets/aa45a854-76c4-40e0-9187-acb48a87c056" />


 
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.ldrmodules (Detecta DLLs que estão rodando mas não estão devidamente registradas. "DLL Injection".)
 <img width="921" height="628" alt="image" src="https://github.com/user-attachments/assets/3bb33948-4b73-4a1b-b4e9-2a1de211453e" />

	

Arquivos e Registro
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.registry.hivelist (Localiza as "colmeias" do registro na memória.)
 <img width="921" height="251" alt="image" src="https://github.com/user-attachments/assets/bab2a96c-f105-405b-8830-243f2ff109e0" />

PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.registry.userassist(Mostra quais programas o usuário executou recentemente e quantas vezes.)
 <img width="921" height="175" alt="image" src="https://github.com/user-attachments/assets/6708dd93-3015-496d-bfe6-3622462bbf4f" />


5. Extração (Dump)
•	windows.dumpfiles: Extrai arquivos da memória.
 <img width="921" height="234" alt="image" src="https://github.com/user-attachments/assets/aa8e2923-b9e5-4f14-92b8-0169f3020bbc" />
<img width="921" height="497" alt="image" src="https://github.com/user-attachments/assets/af67d1cd-2dcd-48ef-bcbc-d24abcfe2650" />

 
•	windows.memmap --dump: Extrai toda a memória de um processo específico.

