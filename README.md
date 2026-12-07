# TechLab OS

An interactive networking and IT support training simulator. The Campus Pro edition offers a Portuguese-language lab for practicing first-line troubleshooting in the browser.

[Abrir a demonstração](https://noahfoster2112.github.io/techlab-os/)

## Capturas

![Tela inicial do TechLab OS](docs/campus.png)

![Aula de redes na Academia](docs/academia.png)

## Prática

- Investigue falhas de conectividade, resolução de nomes e concessão de endereços.
- Compare IP, máscara, gateway e DNS em cenários simulados.
- Consulte a tabela ARP e siga os exercícios da Central de Missões.

## Primeiro exercício

Na tela inicial, clique em **Continuar** e entre no Windows da Juliana. Abra **Prompt de Comando** para comparar `ipconfig /all`, `ping` e `nslookup`. Comece verificando o endereço IP e o gateway, depois compare a conectividade por endereço com a resolução por nome. Registre a primeira evidência antes de pedir uma dica.

Se está começando do zero, abra **Estudar na Academia** e comece pela aula **O que é uma rede?**.

## Como executar

Abra `index.html` em um navegador moderno. O HTML inclui os recursos do aplicativo e o runtime React. Para servir a aplicação localmente, execute `python -m http.server 8000` nesta pasta e abra `http://localhost:8000`.

O terminal aplica os comandos ao cenário do laboratório. O simulador guarda o progresso no armazenamento local do navegador.

## Código e dependências

O repositório contém o HTML original recuperado da edição Campus Pro Final, com JavaScript compilado. A licença MIT dos componentes React, React DOM e Scheduler distribuídos com o aplicativo está em [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
