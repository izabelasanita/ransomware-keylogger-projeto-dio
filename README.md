# Simulação de Ransomware e Keylogger com Python

## 1. Sobre o projeto

Este projeto consiste em uma atividade prática de **Cibersegurança**, desenvolvida durante o bootcamp de Cibersegurança da DIO, com o objetivo de compreender o funcionamento de dois tipos de malware: **Ransomware** e **Keylogger**.

Utilizando a linguagem Python e bibliotecas específicas, foram desenvolvidos scripts educacionais para simular comportamentos associados a essas ameaças:

- **Ransomware:** criptografia de arquivos de teste utilizando a biblioteca Fernet, geração de uma chave e implementação de um script para recuperação dos arquivos.
- **Keylogger:** implementação de um script com `pynput` para estudar a captura de eventos do teclado e o registro das informações em um arquivo `.txt`.
- **Keylogger com envio de e-mail:** estudo da integração entre captura de eventos, armazenamento temporário de informações e comunicação por SMTP.

Além da implementação dos códigos, a atividade permitiu estudar como essas ameaças podem comprometer a confidencialidade e a disponibilidade das informações, bem como identificar medidas de prevenção e defesa.

> **Aviso:** este projeto possui finalidade exclusivamente educacional. Os exemplos foram desenvolvidos para estudar o comportamento de malwares simulados, sem utilização contra terceiros. Os testes de criptografia devem ser limitados a arquivos descartáveis em diretórios de laboratório.

## 2. Objetivos

- Compreender o funcionamento básico de Ransomware e Keylogger.
- Utilizar Python para simular comportamentos associados a malwares.
- Implementar criptografia e descriptografia de arquivos utilizando Fernet.
- Estudar a biblioteca `pynput` e a captura de eventos do teclado.
- Conhecer a integração entre Python e serviços de e-mail utilizando SMTP.
- Identificar limitações de execução relacionadas ao sistema operacional e ao ambiente gráfico.
- Registrar os experimentos, dificuldades e aprendizados.
- Estudar medidas de prevenção, detecção e mitigação de ameaças.

## 3. Ambiente e ferramentas utilizadas

| Componente | Utilização |
|---|---|
| Python 3 | Linguagem utilizada no desenvolvimento dos scripts. |
| Visual Studio Code | Editor utilizado para escrever e executar os códigos. |
| Pop!_OS | Sistema operacional utilizado durante os testes. |
| Wayland | Ambiente gráfico utilizado na sessão do sistema. |
| cryptography | Biblioteca utilizada para criptografia e descriptografia com Fernet. |
| pynput | Biblioteca utilizada no estudo da captura de eventos do teclado. |
| smtplib | Biblioteca padrão do Python utilizada para comunicação com servidores SMTP. |
| email.mime | Utilizada para estruturar o conteúdo das mensagens de e-mail. |
| threading | Utilizada para estudar a execução de tarefas em intervalos de tempo. |

### 3.1. Bibliotecas utilizadas

Para os exemplos, foram utilizadas bibliotecas externas e módulos nativos do Python.

Instalação das dependências externas:

```bash
pip install cryptography pynput
```

**Explicação:**

- `pip`: gerenciador de pacotes do Python.
- `cryptography`: disponibiliza recursos de criptografia.
- `pynput`: permite trabalhar com eventos de teclado e mouse.

Os módulos `os`, `smtplib`, `email.mime` e `threading` fazem parte da biblioteca padrão do Python, não sendo necessária uma instalação separada.

## 4. Desenvolvimento do Ransomware simulado

O primeiro exercício consistiu no desenvolvimento de um script que simula o comportamento de um ransomware.

O objetivo foi compreender como arquivos podem ter seu conteúdo criptografado e como uma chave específica é necessária para recuperar as informações originais.

Para isso, foram utilizados dois scripts:

- `ransomware.py`: responsável pela geração da chave, criptografia dos arquivos e criação de uma mensagem simulada de resgate.
- `descriptografar.py`: responsável por carregar a chave e recuperar o conteúdo original dos arquivos.

### 4.1. Geração da chave de criptografia

Foi utilizada a biblioteca `cryptography`, especificamente o módulo Fernet.

O Fernet implementa criptografia simétrica autenticada. Isso significa que a mesma chave utilizada para criptografar os dados é necessária para descriptografá-los.

No script, a geração da chave é realizada pela função:

```python
def gerar_chave():
    chave = Fernet.generate_key()
    with open("chave.key", "wb") as chave_file:
        chave_file.write(chave)
```

**Explicação:**

- `Fernet.generate_key()`: gera uma chave de criptografia.
- `open("chave.key", "wb")`: cria o arquivo da chave em modo de escrita binária.
- `chave_file.write(chave)`: grava a chave gerada no arquivo.

O arquivo `chave.key` é essencial para a recuperação dos arquivos criptografados.

### 4.2. Carregamento da chave

Após sua geração, a chave precisa ser carregada para utilização nas operações de criptografia.

```python
def carregar_chave():
    return open("chave.key", "rb").read()
```

**Explicação:**

- `rb`: abre o arquivo em modo de leitura binária.
- `read()`: recupera o conteúdo armazenado no arquivo.

### 4.3. Criptografia dos arquivos

A função `criptografar_arquivo()` é responsável por ler o conteúdo de um arquivo, realizar a criptografia e gravar os dados transformados.

```python
def criptografar_arquivo(arquivo, chave):
    f = Fernet(chave)

    with open(arquivo, "rb") as file:
        dados = file.read()

    dados_encriptados = f.encrypt(dados)

    with open(arquivo, "wb") as file:
        file.write(dados_encriptados)
```

**Explicação:**

- `Fernet(chave)`: inicializa o mecanismo de criptografia utilizando a chave fornecida.
- `open(arquivo, "rb")`: abre o arquivo para leitura binária.
- `file.read()`: lê os dados originais.
- `f.encrypt(dados)`: realiza a criptografia.
- `open(arquivo, "wb")`: abre o arquivo em modo de escrita binária.
- `file.write(dados_encriptados)`: grava o conteúdo criptografado.

### 4.4. Localização dos arquivos de teste

Foi implementada uma função utilizando o módulo `os` para percorrer os diretórios e identificar os arquivos que fazem parte do exercício.

```python
def encontrar_arquivos(diretorio):
    lista = []

    for raiz, _, arquivos in os.walk(diretorio):
        for nome in arquivos:
            caminho = os.path.join(raiz, nome)

            if nome != "ransomware.py" and not nome.endswith(".key"):
                lista.append(caminho)

    return lista
```

**Explicação:**

- `os.walk()`: percorre os diretórios e seus subdiretórios.
- `os.path.join()`: combina o caminho do diretório com o nome do arquivo.
- `not nome.endswith(".key")`: evita adicionar arquivos com extensão `.key` à lista.
- `lista.append(caminho)`: adiciona os caminhos encontrados à lista.

O script utiliza o diretório `test_files` como referência para localizar os arquivos do laboratório.

### 4.5. Mensagem de resgate

Para representar o comportamento característico de um ransomware, foi criada uma função que gera um arquivo de texto com uma mensagem simulada de resgate.

O arquivo criado recebe o nome `LEIA ISSO.txt`.

A mensagem informa que os arquivos foram criptografados e apresenta uma solicitação fictícia de pagamento.

Essa etapa possui finalidade demonstrativa, reproduzindo um dos comportamentos associados a esse tipo de ameaça.

### 4.6. Execução principal

A função `main()` organiza as etapas do script:

1. Gera uma chave de criptografia.
2. Carrega a chave gerada.
3. Localiza os arquivos dentro de `test_files`.
4. Percorre a lista e realiza a criptografia.
5. Cria a mensagem simulada de resgate.

Ao final, o programa apresenta a mensagem:

```text
Ransomware executado! Arquivos criptografados!
```

### 4.7. Descriptografia dos arquivos

Após estudar a criptografia, foi desenvolvido um segundo script para compreender o processo inverso.

O arquivo `descriptografar.py` utiliza a mesma biblioteca Fernet.

A função responsável pela recuperação é:

```python
def descriptografar_arquivo(arquivo, chave):
    f = Fernet(chave)

    with open(arquivo, "rb") as file:
        dados = file.read()
        dados_descriptografados = f.decrypt(dados)

    with open(arquivo, "wb") as file:
        file.write(dados_descriptografados)
```

**Explicação:**

- `Fernet(chave)`: inicializa o mecanismo utilizando a chave original.
- `file.read()`: lê os dados criptografados.
- `f.decrypt(dados)`: recupera o conteúdo original.
- `file.write(dados_descriptografados)`: grava novamente os dados recuperados.

O script também utiliza a função `encontrar_arquivos()` para localizar os arquivos do diretório de teste.

Ao finalizar, apresenta a mensagem:

```text
Arquivos restaurados com sucesso!
```

### 4.8. Cuidados importantes

A chave de criptografia deve ser preservada com segurança. Sem ela, a recuperação dos arquivos pode se tornar inviável.

Também é importante observar que o script apresentado gera uma nova chave sempre que o ransomware é executado. Portanto, executar novamente o programa sobre arquivos já criptografados pode comprometer a possibilidade de recuperação com a chave anterior.

Por esse motivo, a implementação deve ser estudada exclusivamente com arquivos descartáveis e cópias de laboratório.

### 4.9. Resultado obtido

Após o desenvolvimento dos dois scripts, foi realizado um teste prático utilizando arquivos de texto dentro do diretório `test_files`.

Primeiramente, foi executado o `ransomware.py`. O terminal apresentou a mensagem de conclusão da execução e foi possível observar que o conteúdo do arquivo de teste havia sido criptografado, deixando de apresentar o texto original de forma legível.

Em seguida, foi executado o `descriptografar.py`, utilizando a chave gerada anteriormente.

O terminal apresentou a mensagem de restauração concluída, demonstrando que o processo inverso foi executado com sucesso.

**Resultados observados:**

| Etapa | Resultado |
|---|---|
| Execução do ransomware | Script executado sem erros aparentes. |
| Criptografia | Conteúdo do arquivo `.txt` alterado e tornado ilegível. |
| Execução da descriptografia | Script executado utilizando a chave original. |
| Recuperação | Processo de descriptografia concluído com sucesso. |

### 4.10. Evidências

**Execução do ransomware:**

![Execução do ransomware no terminal](images/01-ransomware.png)

**Execução do script de descriptografia:**

![Execução do descriptografar.py](images/02-descriptografia.png)

## 5. Desenvolvimento do Keylogger

Na segunda parte da atividade, foi desenvolvido um exemplo de Keylogger utilizando Python e a biblioteca `pynput`.

O objetivo foi estudar como eventos do teclado podem ser identificados e representados em um arquivo de texto.

O script desenvolvido recebeu o nome `keylogger.py` e utiliza a função `on_press()` para tratar os eventos recebidos.

### 5.1. Biblioteca pynput

A biblioteca utilizada foi importada da seguinte maneira:

```python
from pynput import keyboard
```

O módulo `keyboard` disponibiliza recursos para trabalhar com eventos relacionados ao teclado.

### 5.2. Tratamento dos eventos

Foi definida uma estrutura chamada `IGNORAR`, contendo algumas teclas modificadoras, como Shift, Ctrl, Alt e Caps Lock.

O objetivo dessa estrutura era diferenciar teclas que possuem caracteres associados de teclas especiais.

O tratamento dos eventos foi organizado utilizando uma estrutura `try/except`.

- `try`: tenta acessar o atributo `key.char`, utilizado para representar caracteres comuns.
- `except AttributeError`: trata eventos que não possuem esse atributo, como algumas teclas especiais.

O código também contempla representações específicas para espaço, Enter, Tab, Backspace e Esc.

### 5.3. Registro em arquivo

O arquivo utilizado para armazenar os registros recebe o nome `log.txt`.

Foi utilizado o modo de abertura `"a"`, que permite adicionar conteúdo ao final de um arquivo existente, preservando os registros anteriores.

A codificação utilizada foi `UTF-8`.

### 5.4. Listener

Ao final do script, foi utilizada a estrutura:

```python
with keyboard.Listener(on_press=on_press) as listener:
    listener.join()
```

O `keyboard.Listener` é responsável por acompanhar os eventos disponibilizados pelo ambiente, enquanto `listener.join()` mantém o programa aguardando a finalização do listener.

### 5.5. Problema encontrado durante a execução

Durante os testes, o script não apresentou o comportamento esperado: o arquivo `log.txt` não recebeu os registros e a função `on_press()` não apresentou a execução observável esperada.

Inicialmente, foi verificado se a biblioteca estava instalada corretamente.

Foi realizado um teste de importação:

```bash
python3 -c "import pynput; print('pynput instalado corretamente')"
```

O resultado confirmou que a biblioteca estava disponível no ambiente Python.

Em seguida, foi verificado o tipo de sessão gráfica:

```bash
echo $XDG_SESSION_TYPE
```

O resultado obtido foi:

```text
wayland
```

A partir dessa verificação, foi identificada uma possível limitação relacionada ao ambiente gráfico.

O Wayland possui restrições de segurança que limitam a captura global de eventos de teclado por aplicações comuns. Isso pode impedir que bibliotecas como `pynput` recebam os eventos esperados fora de seu próprio contexto.

Durante a execução, também foi observado o seguinte registro no terminal:

```text
KeyboardInterrupt
```

Esse registro indica que a execução foi interrompida, não sendo, isoladamente, a causa do problema de captura.

**Resultado:** a biblioteca foi instalada corretamente, mas não foi possível validar o funcionamento esperado do script no ambiente utilizado.

> **Observação:** a incompatibilidade com o Wayland foi identificada como uma possível explicação para o comportamento observado, mas não foi realizado um teste comparativo em uma sessão X11 para confirmar definitivamente essa hipótese.

### 5.6. Evidência do problema de execução

Durante a tentativa de execução do `keylogger.py`, o terminal apresentou a interrupção do processo, identificada pela mensagem `KeyboardInterrupt`.

A captura de tela registra o comportamento observado durante o teste e complementa a investigação da limitação encontrada no ambiente Pop!_OS com Wayland.

![Erro durante a execução do Keylogger](imagens/03-erro-keylogger.png)

## 6. Keylogger com envio de e-mail

Como etapa complementar, foi desenvolvido o arquivo `keylogger_email.py`.

O objetivo dessa etapa foi estudar a integração entre diferentes módulos do Python, especialmente os relacionados à comunicação por e-mail e ao agendamento de tarefas.

Foram utilizados:

| Biblioteca ou módulo | Utilização |
|---|---|
| pynput | Estudo da captura de eventos do teclado. |
| smtplib | Comunicação com o servidor SMTP. |
| email.mime.text | Estruturação do conteúdo textual da mensagem. |
| threading.Timer | Agendamento de tarefas em intervalos de tempo. |

### 6.1. Variáveis e configurações

O script utiliza uma variável chamada `log`, inicialmente vazia, para representar o armazenamento temporário dos dados.

Também foram definidas variáveis para representar:

- `EMAIL_ORIGEM`: endereço utilizado como remetente.
- `EMAIL_DESTINO`: endereço utilizado como destinatário.
- `SENHA_EMAIL`: credencial de autenticação do serviço de e-mail.

No código apresentado, esses valores são exemplos fictícios.

**Importante:** credenciais reais, senhas de aplicativos e tokens nunca devem ser publicados em repositórios públicos do GitHub.

### 6.2. Estrutura da mensagem

Foi utilizada a classe `MIMEText` para estruturar uma mensagem de texto.

O módulo `email.mime.text` permite definir o conteúdo textual de uma mensagem, enquanto os campos de cabeçalho identificam o remetente, o destinatário e o assunto.

### 6.3. Comunicação SMTP

O script utiliza o módulo `smtplib`, responsável pela comunicação com servidores de e-mail.

Foi utilizado o servidor SMTP do Gmail como exemplo, com a porta 587 e inicialização de uma conexão protegida por TLS.

A atividade permitiu conhecer conceitos como autenticação SMTP, envio de mensagens e tratamento de exceções durante a comunicação.

### 6.4. Agendamento de tarefas

Também foi estudado o módulo `threading`, especificamente a classe `Timer`.

Esse recurso permite agendar a execução de uma função após determinado intervalo de tempo.

No código apresentado, o intervalo definido foi de 60 segundos.

### 6.5. Limitações encontradas

O script de envio de e-mail depende do recebimento dos eventos do teclado para produzir os dados que seriam utilizados na mensagem.

Como a captura não apresentou o comportamento esperado no ambiente Wayland, não foi possível validar o funcionamento completo da integração.

Além disso, o código foi desenvolvido como exercício de estudo e não teve seu envio SMTP validado com credenciais reais.

Portanto, não foi possível confirmar o funcionamento completo do fluxo de comunicação.

## 7. Observações sobre execução em segundo plano (.pyw)

Durante as aulas, também foi estudada a extensão `.pyw`.

Essa extensão está associada à execução de scripts Python sem a abertura de uma janela de console em ambientes Windows, dependendo da instalação utilizada.

Entretanto, é importante diferenciar a ausência de uma janela de terminal da execução efetivamente em segundo plano.

No Linux, como no Pop!_OS utilizado neste projeto, simplesmente alterar a extensão de `.py` para `.pyw` não garante esse comportamento.

A extensão também não elimina as restrições de segurança do Wayland.

Esse aprendizado permitiu compreender que o comportamento de um script Python pode variar de acordo com o sistema operacional e o ambiente de execução.

## 8. Comparação dos cenários

| Cenário | Tecnologia principal | Objetivo | Resultado |
|---|---|---|---|
| 1 — Ransomware | Python e Fernet | Simular criptografia e recuperação de arquivos. | Criptografia e descriptografia executadas e validadas com arquivos de teste. |
| 2 — Keylogger | Python e pynput | Estudar eventos do teclado e registro em arquivo. | Captura não validada no ambiente Wayland. |
| 3 — Keylogger com e-mail | Python, pynput e smtplib | Estudar integração com comunicação SMTP. | Fluxo completo não validado devido à limitação da captura e à ausência de teste SMTP. |

## 9. Recomendações gerais de segurança

A realização dos exercícios permitiu observar dois aspectos importantes da segurança da informação: a disponibilidade dos dados e a confidencialidade das informações digitadas.

Algumas medidas que ajudam a prevenir e reduzir os impactos dessas ameaças são:

1. **Antivírus e EDR:** utilizar ferramentas de proteção capazes de identificar comportamentos suspeitos, como alterações em massa de arquivos e atividades incomuns de processos.
2. **Backups periódicos:** manter cópias de segurança atualizadas, preferencialmente isoladas do ambiente principal, para facilitar a recuperação após incidentes de ransomware.
3. **Privilégio mínimo:** evitar executar programas com permissões administrativas desnecessárias.
4. **Atualizações:** manter o sistema operacional, aplicativos e bibliotecas atualizados.
5. **Firewall:** restringir conexões desnecessárias e controlar o tráfego de entrada e saída.
6. **Sandboxing:** utilizar ambientes isolados para analisar programas suspeitos e estudar comportamentos de malware.
7. **Monitoramento:** acompanhar atividades de processos, alterações em arquivos e comportamentos incomuns do sistema.
8. **Conscientização:** evitar executar arquivos desconhecidos, abrir anexos suspeitos ou instalar programas de fontes não confiáveis.
9. **Proteção de credenciais:** utilizar autenticação multifator e nunca armazenar senhas ou tokens diretamente em códigos publicados.
10. **Controle de aplicações:** limitar a execução de programas não autorizados e monitorar aplicações com comportamentos incomuns.

## 10. Conclusão

A atividade permitiu estudar, por meio da implementação de scripts em Python, o funcionamento básico de dois tipos de malware: Ransomware e Keylogger.

Na primeira parte, foi desenvolvido um exemplo de criptografia de arquivos utilizando Fernet, acompanhado de um script de descriptografia. Essa etapa possibilitou compreender a utilização de chaves criptográficas e a importância de preservar os mecanismos necessários para a recuperação dos dados. Os testes realizados demonstraram que foi possível criptografar um arquivo de texto e posteriormente recuperar seu conteúdo original utilizando a chave gerada.

Na segunda parte, foram desenvolvidos exemplos utilizando `pynput` para estudar eventos do teclado e seu registro em arquivos. Também foi explorada a integração com SMTP, por meio de módulos da biblioteca padrão do Python.

Entretanto, os testes dos exemplos de Keylogger apresentaram limitações no ambiente utilizado. A investigação identificou que o sistema estava utilizando Wayland, cujo modelo de segurança pode restringir a captura global de eventos de teclado. Dessa forma, não foi possível validar o funcionamento esperado desses scripts.

A experiência também demonstrou a importância de investigar o ambiente de execução, verificar dependências e diferenciar erros de programação de limitações relacionadas ao sistema operacional.

Além da parte prática, o projeto reforçou a importância de mecanismos defensivos, como backups, controle de permissões, monitoramento, proteção de credenciais e utilização de ambientes isolados.

O principal aprendizado foi compreender não apenas como essas ameaças podem funcionar, mas também quais riscos representam e quais medidas podem ser utilizadas para prevenir e reduzir seus impactos.

---

## 11. Ferramentas e referências

- [Python — Documentação Oficial](https://docs.python.org/3/)
- [Cryptography — Documentação Oficial](https://cryptography.io/)
- [Fernet — Symmetric Encryption](https://cryptography.io/en/latest/fernet/)
- [pynput — Documentação e instalação](https://pypi.org/project/pynput/)
- [smtplib — Documentação Oficial](https://docs.python.org/3/library/smtplib.html)