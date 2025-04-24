Pesquisa rapida no chat gpt:



como criar um comando python via pycharm para cadastrar/descadastrar impressoras na rede depois verificar os a quantidade de toners nas impressoras 


O ChatGPT disse:
Ótima ideia! Vou te mostrar um caminho para criar um script Python no PyCharm que te ajude a cadastrar/descadastrar impressoras na rede e verificar os níveis de toner.

Passos principais:
💻 Estrutura do Projeto no PyCharm
Você pode criar algo assim:

php
Copiar
Editar
gerenciador_impressoras/
├── main.py                    (Arquivo principal que executa os comandos)
├── impressora_manager.py      (Funções para cadastrar/descadastrar impressoras)
├── toner_checker.py           (Funções para verificar toners)
├── impressoras.json           (Arquivo para registrar as impressoras cadastradas)
└── requirements.txt           (Dependências, caso use bibliotecas externas)
📄 Exemplo de implementação
1️⃣ Arquivo: impressora_manager.py
python
Copiar
Editar
import json

ARQUIVO_IMPRESSORAS = "impressoras.json"

def carregar_impressoras():
    try:
        with open(ARQUIVO_IMPRESSORAS, 'r') as file:
            return json.load(file)
    except FileNotFoundError:
        return {}

def salvar_impressoras(impressoras):
    with open(ARQUIVO_IMPRESSORAS, 'w') as file:
        json.dump(impressoras, file, indent=4)

def cadastrar_impressora(nome, ip):
    impressoras = carregar_impressoras()
    impressoras[nome] = {"ip": ip}
    salvar_impressoras(impressoras)
    print(f"Impressora {nome} cadastrada com sucesso.")

def descadastrar_impressora(nome):
    impressoras = carregar_impressoras()
    if nome in impressoras:
        del impressoras[nome]
        salvar_impressoras(impressoras)
        print(f"Impressora {nome} removida.")
    else:
        print(f"Impressora {nome} não encontrada.")
2️⃣ Arquivo: toner_checker.py
Aqui você pode usar SNMP (protocolo comum para checar status de impressoras de rede).

Instalar lib:

bash
Copiar
Editar
pip install pysnmp
python
Copiar
Editar
from pysnmp.hlapi import *

def consultar_toner(ip):
    oid_toner = '1.3.6.1.2.1.43.11.1.1.9.1.1'  # Esse é um exemplo genérico, pode variar por modelo.
    errorIndication, errorStatus, errorIndex, varBinds = next(
        getCmd(SnmpEngine(),
               CommunityData('public', mpModel=0),
               UdpTransportTarget((ip, 161)),
               ContextData(),
               ObjectType(ObjectIdentity(oid_toner)))
    )
    if errorIndication:
        return f"Erro SNMP: {errorIndication}"
    elif errorStatus:
        return f"Erro SNMP: {errorStatus.prettyPrint()}"
    else:
        for varBind in varBinds:
            return f"Toner atual: {varBind[1]}%"  # Ajustar para o modelo correto de impressora

3️⃣ Arquivo: main.py
python
Copiar
Editar
from impressora_manager import cadastrar_impressora, descadastrar_impressora, carregar_impressoras
from toner_checker import consultar_toner

def main():
    while True:
        print("\n--- Gerenciador de Impressoras ---")
        print("1. Cadastrar Impressora")
        print("2. Descadastrar Impressora")
        print("3. Verificar Toner de Todas")
        print("4. Sair")

        opcao = input("Escolha a opção: ")

        if opcao == '1':
            nome = input("Nome da impressora: ")
            ip = input("IP da impressora: ")
            cadastrar_impressora(nome, ip)

        elif opcao == '2':
            nome = input("Nome da impressora: ")
            descadastrar_impressora(nome)

        elif opcao == '3':
            impressoras = carregar_impressoras()
            for nome, dados in impressoras.items():
                status = consultar_toner(dados['ip'])
                print(f"{nome} ({dados['ip']}): {status}")

        elif opcao == '4':
            break

        else:
            print("Opção inválida, tente novamente.")

if __name__ == "__main__":
    main()
📂 impressoras.json
Arquivo JSON para registrar impressoras:

json
Copiar
Editar
{
    "Impressora_Sala": {
        "ip": "192.168.1.100"
    },
    "Impressora_Recepcao": {
        "ip": "192.168.1.101"
    }
}
✅ Rodando no PyCharm
Crie o projeto no PyCharm.

Copie os arquivos que te passei.

Rode main.py.

Teste cadastrando, descadastrando e consultando os toners.

⚠️ Observação Importante
OID (identificador SNMP) varia conforme a marca/modelo da impressora. Você pode precisar ajustar conforme suas impressoras.

Caso suas impressoras tenham interface web (como HP, Brother), outra forma seria fazer scraping via requests/BeautifulSoup em vez de SNMP.

💡 Quer que eu crie esse projeto zipado para você? Ou prefere que eu te ajude a ajustar para o seu ambiente específico? Qual marca/modelo você vai gerenciar?