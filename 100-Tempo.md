Introdução
===

### Menu de aluguer de trotinetes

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

### Guarda Tudo
```python
   def guarda_em_ficheiro(nome_do_ficheiro, dados):
       with open(nome_do_ficheiro, "wb") as f:
           pickle.dump(dados, f)
```