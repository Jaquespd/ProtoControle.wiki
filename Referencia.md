## Chamada de funções:


### GET =>


### RELOGIO

Retorna o relógio interno. 
json = {hora:12,minuto:31,segundo:27}


### PORTAS

Retorna o estado das portas.
json = [{id:1,estado:1},{id:2,estado:1},{id:3,estado:1},{id:4,estado:1}]


### QXT

Retorna a programacao interna.
json = [{id:1,HoraLigar:12:31:27,HoraDesligar:13:31:27},{id:1,HoraLigar:12:31:27,HoraDesligar:13:31:27},...]


### POST =>


### HORA{hora:12,minuto:31,segundo:27}
Atualiza o relógio interno. 


### ATIVAR[{id:1,estado:1},{id:2,estado:1},{id:3,estado:1},{id:4,estado:1}]
Ativa o estado das portas.


### QXT[{id:1,HoraLigar:12:31:27,HoraDesligar:13:31:27},{id:1,HoraLigar:12:31:27,HoraDesligar:13:31:27},...]
Atualiza a programacao interna.


