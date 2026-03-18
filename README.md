# VolatilityFramework
Aqui eu utilizo o aplicativo volatility no windows, com o fim de realizar uma analise forense


Investigação de processos:
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.pslist
 
•  windows.psscan: Localiza processos que já foram encerrados ou que foram ocultados por Rootkits (que o pslist normal não veria).
•  windows.pstree: Mostra a hierarquia (quem é pai de quem). É excelente para ver se um processo legítimo (como o lsass.exe) foi lançado por um pai estranho.
•  windows.cmdline: Essencial. Mostra exatamente o comando que lançou o processo (ex: scripts do PowerShell ou parâmetros de um malware).
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.cmdline
 

Atividade de Rede
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.netscan
 
Detecção de Malware (Caça Ativa)
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.malfind


 
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.ldrmodules
 
	

Arquivos e Registro
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.registry.hivelist
 
PS C:\Users\vboxuser\Desktop\volatility3-win-exes-2.27.0> .\vol.exe -f oi.raw windows.registry.userassist
 

5. Extração (Dump)
Se você achou um processo suspeito (como aquele MRCv120 (1).ex), você pode "retirá-lo" da memória para analisar o arquivo em si:
•	windows.dumpfiles: Extrai arquivos da memória.
 
 
•	windows.memmap --dump: Extrai toda a memória de um processo específico.

