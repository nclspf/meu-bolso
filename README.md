# MeuBolso 1.0

Controle mensal de receitas e despesas em reais. Feito com HTML, CSS e JavaScript, sem bibliotecas externas.

## Primeiro uso

1. Se baixou o ZIP, escolha **Extrair tudo**. Guarde a pasta em um lugar fixo.
2. Abra **index.html** com dois cliques em um navegador atualizado, fora do modo privado.
3. Clique em **Novo lançamento**. Selecione **Receita**, escreva Salário, digite 3000 e escolha a categoria Salário. Confira a data e salve.
4. Cadastre uma **Despesa** chamada Mercado, no valor de 250,50, em Alimentação no mesmo mês. Digite valores sem ponto de milhar.
5. Confira o saldo de R$ 2.749,50 e o gráfico. Recarregue a página para conferir a gravação. Exclua os exemplos antes de usar valores reais.

Use as setas para navegar entre meses. O saldo considera apenas o mês selecionado, sem acumular meses anteriores. Editar permite corrigir a data e mover um lançamento para outro mês. O botão no topo alterna o tema.

## Privacidade

Os dados ficam no armazenamento local do navegador, sem senha ou sincronização. Use o mesmo navegador, perfil e caminho do arquivo. Mover ou renomear o arquivo, limpar dados ou usar navegação privada pode causar perda de acesso aos lançamentos. O comportamento do armazenamento em arquivos locais varia entre navegadores. Use uma aba por vez.

**Exportar CSV** salva todos os meses para consulta em planilha. O aplicativo ainda não importa CSV. Guarde o arquivo em local privado e fora do repositório. Nunca publique seus dados financeiros.

## Onde estudar o código

Abra index.html em um editor de texto. A seção style controla a aparência, main organiza a página e script contém a lógica. A função summary calcula os totais em centavos. A função draw atualiza o painel.

