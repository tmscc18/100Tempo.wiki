Introdução
===
### Main

> Main menu da aplicação - Direciona aos locais adequados consuante a escolha
```python
   print("""
        *********************************************************************
        :                   A trote - aluguer de trotinetas                 : 
        *********************************************************************
        :                                                                   :
        : tn - nova trotineta       tl - lista veiculos                     :
        : un - novo utilizador      ul - lista utilizadores                 :
        : an - novo aluguer         al - lista aluguers                     :
        :                                                                   :
        : rp - novo reporte         rl - lista reportes                     :
        : ...                                                               :
        : g - guarda tudo           c - carrega tudo                        :
        :                                                                   :
        : x - sair                                                          :
        :                                                                   :
        *********************************************************************
        """)
```
>def pergunta_id  
&nbsp;&nbsp;&nbsp;:param questao: "Qual o seu id de cliente?"  
&nbsp;&nbsp;&nbsp;:param lista: lista_de_utilizadores  
&nbsp;&nbsp;&nbsp;:return: idx (tabela)  
&nbsp;&nbsp;&nbsp;:verificação da existencia de valores pre-existentes noutra lista

>def guarda_as_listas_em_ficheiros  
&nbsp;&nbsp;&nbsp;:param lista_de_utilizadores: lista_de_utilizadores  
&nbsp;&nbsp;&nbsp;:param lista_de_veiculos: lista_de_veiculos  
&nbsp;&nbsp;&nbsp;:return: Guarda as listas nos ficheiros apropriados

### Criar Trotinetes
```python
    while True:
        try:
            marca = str(input("marca? "))
            modelo = input("modelo? ").upper()
            print("Bateria: 10 KM ´single charge´")

            return {"marca": marca, "matricula": modelo}

        except (TypeError, ValueError):
            print("\nValor inserido inálido. Use apenas letras para a Marca\n")
            continue
```
>def cria_trotineta  
&nbsp;&nbsp;&nbsp;Pede ao utilizador para introduzir uma nova trotineta  
&nbsp;&nbsp;&nbsp;:return: dicionario com uma trotineta na forma, \  
&nbsp;&nbsp;&nbsp;{"marca": marca, \  
&nbsp;&nbsp;&nbsp;"matricula": modelo}

>def imprime_lista_de_trotinetas  
&nbsp;&nbsp;&nbsp;Obtem a lista guardada no ficheiro e imprime essa lista  
&nbsp;&nbsp;&nbsp;:return:  
&nbsp;&nbsp;&nbsp;:param lista_de_veiculos:

### Criar Utilizadores
```python
   while True:
        try:
            nome = str(input("\nNome? "))
            email = str(input("Email? "))
            telemovel = int(input("Telemovel? "))
            password = input("Password? ")
            return {"nome": nome, "email": email, "telemovel": telemovel, "password": password}

        except (TypeError, ValueError):
            print("\nValor inserido inálido. Use apenas digidos para o Telemóvel e letras para os outros campos\n")
            continue
```
>def cria_novo_utilizador  
&nbsp;&nbsp;&nbsp;Pede os dados de um novo utilizador  
&nbsp;&nbsp;&nbsp;:return: dicionario com o novo utilizador, \  
&nbsp;&nbsp;&nbsp;{"nome": nome, \  
&nbsp;&nbsp;&nbsp;"email": email, \  
&nbsp;&nbsp;&nbsp;"telemovel": telemovel, \  
&nbsp;&nbsp;&nbsp;"password": password}

>def imprime_lista_de_utilizadores  
&nbsp;&nbsp;&nbsp;Obtem a lista guardada no ficheiro e imprime essa lista  
&nbsp;&nbsp;&nbsp;:return:  
&nbsp;&nbsp;&nbsp;:param lista_de_utilizadores:

### Criar Aluguer
```python
   while True:
        try:
            nif_cliente = int(input("NIF do Cliente? "))
            num_serie_troti = int(input("Modelo da Trotinete? "))

            # datetime object containing current date and time
            now = datetime.now()  # hora e data obtida automaticamente
            hora_data = now.strftime("%d/%m/%Y %H:%M:%S")  # hora e data muda para formato mais legivel
            print("Data e Hora de aluguer? -> ", hora_data)

            estado_troti = int(input("Estado da trotinete(0 a 10)? "))
            if estado_troti >= 0 and estado_troti <= 10:
                pass
            else:
                print("Valor insirido em \"Estado da Trotinete\" é invalido\n")
                continue

            return {"nif": nif_cliente, "serie_trotinete": num_serie_troti, "data_hora": hora_data, "estado": estado_troti}

        except (TypeError, ValueError):
            print("Valor inserido inálido. Use apenas digidos\n")
            continue
```
>def cria_aluguer  
&nbsp;&nbsp;&nbsp;Pede ao utilizador para introduzir um novo aluguer mas tem que haver  
&nbsp;&nbsp;&nbsp;obrigatoriamente uma trotinete e um utilizador antes criado  
&nbsp;&nbsp;&nbsp;:return: dicionario com uma trotineta na forma, \  
&nbsp;&nbsp;&nbsp;{"nif": nif_cliente, \  
&nbsp;&nbsp;&nbsp;"serie_trotinete": num_serie_troti, \  
&nbsp;&nbsp;&nbsp;"data_hora": hora_data, \  
&nbsp;&nbsp;&nbsp;"estado": estado_troti}

>def imprime_lista_de_aluguer  
&nbsp;&nbsp;&nbsp;Obtem a lista guardada no ficheiro e imprime essa lista  
&nbsp;&nbsp;&nbsp;:return:  
&nbsp;&nbsp;&nbsp;:param lista_de_utilizadores:

### Criar Reportes
```python
   while True:
        try:
            print("\nId do Cliente? ->", clientid)
            tipo = str(input("Tipo de report? "))
            story = str(input("Descrição? "))
            return {"clientid": clientid, "tipo": tipo, "story": story}
        except (TypeError, ValueError):
            print("Valor inserido inálido. Use apenas letras\n")
            continue
```
>def cria_report  
&nbsp;&nbsp;&nbsp;Pede ao utilizador para introduzir um novo reporte mas tem que haver obrigatoriamente um &nbsp;&nbsp;&nbsp;utilizador antes criado  
&nbsp;&nbsp;&nbsp;:return: dicionario com um reporte na forma, \  
&nbsp;&nbsp;&nbsp;{"clientid": clientid, \  
&nbsp;&nbsp;&nbsp;"tipo": tipo, \  
&nbsp;&nbsp;&nbsp;"story": story}  

>def imprime_lista_de_report  
&nbsp;&nbsp;&nbsp;Obtem a lista guardada no ficheiro e imprime essa lista  
&nbsp;&nbsp;&nbsp;:return:  
&nbsp;&nbsp;&nbsp;:param lista_de_reporte:

### Imprimir Listas
```python
   if len(lista) > 0:
        # cabecalho da tabela
        lista_a_imprimir = [["id"] + list(lista[0].keys())]
        # dados
        lista_a_imprimir.extend([[id] + list(d.values()) for id, d in enumerate(lista)])

        print(tabulate(lista_a_imprimir, headers="firstrow"))
    else:
        print("lista vazia")
```
>def imprime_lista  
&nbsp;&nbsp;&nbsp;Imprime a :attr:`lista` na forma de uma tabela com um cabeçalho  
&nbsp;&nbsp;&nbsp;Recebe uma lista na forma  
&nbsp;&nbsp;&nbsp;[\  
&nbsp;&nbsp;&nbsp;{"atrib1": valor 1, "atrib2": valor 2, ...}, \  
&nbsp;&nbsp;&nbsp;{"atrib1": valor 1, "atrib2": valor 2, ...},  
&nbsp;&nbsp;&nbsp;...  
&nbsp;&nbsp;&nbsp;]  
&nbsp;&nbsp;&nbsp;e imprime no terminal uma tabela na forma  
&nbsp;&nbsp;&nbsp;==  ======  ======  
&nbsp;&nbsp;&nbsp;id  atrib1  atrib2  
&nbsp;&nbsp;&nbsp;==  ======  ======  
&nbsp;&nbsp;&nbsp;0   valor1  valor2  
&nbsp;&nbsp;&nbsp;1   ...      ...  
&nbsp;&nbsp;&nbsp;==  ======  ======  
&nbsp;&nbsp;&nbsp;:param cabecalho: cabecalho para a listagem  
&nbsp;&nbsp;&nbsp;:param lista: lista a ser impressa

>def imprime_lista_de_dicionarios  
&nbsp;&nbsp;&nbsp;Obtem a lista guardada no ficheiro e imprime essa lista  
&nbsp;&nbsp;&nbsp;:param lista: Lista  
&nbsp;&nbsp;&nbsp;:param Print: Imprime a lista adequadamente indicada anteriormente, por meio do menu


### Carrega Tudo
```python
   def le_de_ficheiro(nome_ficheiro):
      try:
         with open(nome_ficheiro, "rb") as f:
             return pickle.load(f)
      except EOFError:
         print("Ficheiros vazios. Ainda não foram introduzidos todos os dados necessarios")
         pass
```
>def le_de_ficheiro  
&nbsp;&nbsp;&nbsp;:param nome_ficheiro: nome do ficheiro onde estao os dados  
&nbsp;&nbsp;&nbsp;:return: o que leu do ficheiro (depende dos dados guardados)

### Guarda Tudo
```python
   def guarda_em_ficheiro(nome_do_ficheiro, dados):
       with open(nome_do_ficheiro, "wb") as f:
           pickle.dump(dados, f)
```
>def guarda_em_ficheiro  
&nbsp;&nbsp;&nbsp;Obtem a lista guardada no ficheiro e imprime essa lista  
&nbsp;&nbsp;&nbsp;:param nome_do_ficheiro: nome do ficheiro onde vai guardar os dados  
&nbsp;&nbsp;&nbsp;:param dados: dados a serem guardados