# MeuBolso 1.2

Controle mensal de receitas e despesas em reais. Feito com HTML, CSS e JavaScript, sem bibliotecas externas.

## Primeiro uso

1. Se baixou o ZIP, escolha **Extrair tudo**. Guarde a pasta em um lugar fixo.
2. Abra **index.html** com dois cliques em um navegador atualizado, fora do modo privado.
3. Clique em **Novo lançamento**. Selecione **Receita**, escreva Salário, digite 3000 e escolha a categoria Salário. Confira a data e salve.
4. Cadastre uma **Despesa** chamada Mercado, no valor de 250,50, em Alimentação no mesmo mês.
5. Confira o saldo de R$ 2.749,50 e o gráfico. Recarregue a página para conferir a gravação. Exclua os exemplos antes de usar valores reais.

Use as setas para navegar entre meses. O saldo considera apenas o mês selecionado, sem acumular meses anteriores. Editar permite corrigir a data e mover um lançamento para outro mês. O botão no topo alterna o tema.

## Lançamento rápido

Digite 25 e toque em Alimentação para registrar uma despesa de hoje. Para receber, selecione Receita antes de tocar na categoria. A categoria destacada é a última usada nesse tipo e pode ser repetida com Enter. Digite também textos como "uber 18" ou "mercado 45,90" e toque na categoria desejada. Use **+ detalhes** para ajustar a data ou descrição antes de salvar.

## Recorrentes

Em **Novo lançamento**, marque **Repetir todo mês**. A data define o mês inicial. Escolha o dia desejado, de 1 a 31. Ao abrir o app ou visitar um mês desde o início da regra até o mês atual, o app cria a ocorrência daquele mês. Se faltar o dia, usa o último do mês. Meses intermediários são preenchidos quando visitados.

Editar ou excluir uma ocorrência afeta apenas aquele lançamento. Em **Recorrentes**, editar a regra atualiza a ocorrência do mês atual que não tenha sido alterada manualmente e as próximas gerações. Excluir a regra mantém o histórico gerado.

## Atualizar da versão 1.0

Exporte o CSV por precaução e feche a aba antiga. Substitua o index.html no mesmo caminho e use o mesmo perfil do navegador. A primeira gravação converte o histórico automaticamente. A versão antiga não lê o novo formato.

## Privacidade

Os dados ficam no armazenamento local do navegador, sem senha ou sincronização. Use o mesmo navegador, perfil e caminho do arquivo. Mover ou renomear o arquivo, limpar dados ou usar navegação privada pode causar perda de acesso aos lançamentos. O comportamento do armazenamento em arquivos locais varia entre navegadores. Use uma aba por vez.

**Exportar CSV** salva todos os meses para consulta em planilha. O aplicativo ainda não importa CSV. Guarde o arquivo em local privado e fora do repositório. Nunca publique seus dados financeiros.

## Onde estudar o código

Abra index.html em um editor de texto. A seção style controla a aparência, main organiza a página e script contém a lógica. A função summary calcula os totais em centavos. A função draw atualiza o painel.
