# Sistema de Impressão Elgin – Projeto Java

## Objetivo do Projeto
Desenvolver um programa que:
- Estabeleça e encerre conexão com a impressora Elgin
- Ofereça um menu interativo de operações
- Utilize todas as funções da biblioteca fornecida pela impressora
- Implemente lógica usando:
  - Condicionais (if / else / switch)
  - Funções próprias
  - Laços de repetição (para manter o menu aberto)
- Simule um sistema PDV com impressões reais de:
  - Texto
  - QR Code
  - Código de barras
  - XML SAT
  - XML de cancelamento

## Descrição Geral do Sistema
O programa funciona pelo terminal e exibe um menu interativo onde o usuário escolhe operações relacionadas à impressora Elgin.

Operações disponíveis:
- Abrir e fechar conexão
- Imprimir texto
- Imprimir QR Code
- Imprimir código de barras
- Avançar papel
- Realizar corte
- Emitir sinal sonoro
- Abrir gaveta de dinheiro (dois métodos)
- Imprimir XML SAT
- Imprimir XML de cancelamento SAT

Todas as chamadas são feitas pela interface Java/JNA que acessa a DLL, utilizando:

ImpressoraDLL.INSTANCE.NomeDaFuncao()

## Funções da Biblioteca Elgin Utilizadas (DLL)
O sistema utiliza todas as funções obrigatórias da DLL, sendo elas:

- AbreConexaoImpressora(): abre a comunicação com a impressora  
- FechaConexaoImpressora(): encerra a comunicação  
- ImpressaoTexto(): imprime texto simples  
- ImpressaoQRCode(): imprime QR Code  
- ImpressaoCodigoBarras(): imprime código de barras  
- AvancaPapel(): avança o papel  
- Corte(): realiza o corte do papel  
- AbreGavetaElgin(): abre a gaveta usando comando Elgin  
- AbreGaveta(): abre a gaveta por pulso  
- SinalSonoro(): emite sinal sonoro  
- ImprimeXMLSAT(): imprime XML de venda SAT  
- ImprimeXMLCancelamentoSAT(): imprime XML de cancelamento SAT  

## Tecnologias Utilizadas
- Java
- JNA (Java Native Access)
- DLL oficial da Elgin
- Entrada e saída via terminal
- Manipulação de arquivos XML

## Estrutura Geral do Código
### Interface da DLL

public interface ImpressoraDLL extends Library {  
ImpressoraDLL INSTANCE = (ImpressoraDLL) Native.load("CAMINHO_DA_DLL", ImpressoraDLL.class);  
}

### Controle da Conexão
O programa registra:
- Tipo de conexão
- Modelo
- Porta/IP
- Parâmetro  

E bloqueia operações enquanto a conexão estiver fechada.

### Funções Personalizadas
Cada opção do menu chama uma função própria, como:
- ImpressaoTexto()
- ImpressaoQRCode()
- AbreGaveta()
- ImprimeXMLSAT()
- SinalSonoro()

Cada função verifica o estado da conexão:

if (conexaoAberta) {  
    // executa  
} else {  
    // exibe aviso  
}

### Menu Interativo
O programa funciona dentro de um loop while(true), usando switch(escolha), com opções como:  
1 - Configurar conexão  
2 - Abrir conexão  
3 - Impressão de texto  
4 - Impressão de QRCode  
5 - Impressão de código de barras  
6 - Imprimir XML SAT  
7 - Imprimir XML de cancelamento  
8 - Abrir gaveta Elgin  
9 - Abrir gaveta  
10 - Sinal sonoro  
0 - Fechar conexão e sair  

## Como Executar
1. Configure o caminho correto da DLL da impressora Elgin:

Native.load("C:\\caminho\\para\\E1_Impressora01.dll", ImpressoraDLL.class);

2. Execute o arquivo Main.java.  
3. Use o menu para selecionar a operação desejada.

## Fluxo de Funcionamento
1. Configurar conexão  
2. Abrir conexão  
3. Escolher operações no menu  
4. Impressões executadas com corte automático  
5. Pressionar "0" para fechar a conexão e sair  

## Arquivos XML Utilizados
O código utiliza dois arquivos XML:
- XMLSAT.xml – XML de venda  
- CANC_SAT.xml – XML de cancelamento  
Ambos são carregados por caminho absoluto.

## Características Importantes do Projeto
- Utiliza todas as funções obrigatórias da biblioteca Elgin  
- Estrutura modular com funções próprias  
- Uso de laços de repetição  
- Uso de condicionais  
- Menu interativo organizado  
- Verificação do estado da conexão  
- Simulação fiel de um sistema PDV real

## Autores:
- Heitor
- Isabelli
- João Macedo
- Laura Tavares
