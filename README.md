# MeuBolso 1.8

Registre receitas e despesas em reais, acompanhe o saldo de cada mês e veja no gráfico quanto gastou por categoria. O MeuBolso funciona offline em um único arquivo HTML.

[Baixar o MeuBolso 1.8 em ZIP](https://github.com/nclspf/meu-bolso/archive/refs/tags/v1.8.zip) · [Ver novidades da versão](https://github.com/nclspf/meu-bolso/releases/tag/v1.8)

## Como abrir

1. Baixe o ZIP e extraia a pasta. No Windows, clique com o botão direito no ZIP e escolha **Extrair tudo**.
2. Guarde a pasta em um local fixo e abra `index.html` com dois cliques.
3. Volte a usar esse mesmo arquivo, navegador e perfil. Evite a navegação privada.

**Já usa uma versão anterior?** [Veja como atualizar sem mudar o caminho do arquivo](#como-atualizar).

## Como registrar uma despesa ou receita

Em **Lançamento rápido**, digite o valor e toque na categoria. **O toque já salva o lançamento com a data de hoje**, mesmo se você estiver consultando outro mês. Para registrar uma entrada de dinheiro, selecione **Receita** antes de tocar na categoria.

| Para registrar | O que fazer |
| --- | --- |
| Uma compra | Selecione **Despesa**, digite o valor e toque em **Alimentação** ou na categoria desejada. |
| Uma corrida de R$ 18,00 | Em **Despesa**, digite `uber 18` e pressione **Enter**. A sugestão será **Transporte**. |
| Um salário | Selecione **Receita**, digite o valor recebido e toque em **Salário**. |
| Um gasto de outro dia | Digite o valor, abra **+ detalhes**, ajuste a data e confira a categoria antes de salvar. |

**Onde estão as outras categorias?** Com até oito categorias do tipo selecionado, todas aparecem como botões. A partir de nove, aparecem sete botões e o menu **Mais…**. A última categoria usada fica em destaque. Escolher uma opção no menu salva o lançamento na hora.

**Como o Enter escolhe a categoria?** Primeiro, usa a sugestão do texto. Sem sugestão, usa a última categoria do tipo selecionado. Se não houver nenhuma das duas, o app pede que você escolha uma categoria. Para ignorar uma sugestão, toque diretamente na categoria desejada.

Use as setas para mudar de mês. O saldo é a soma das receitas menos as despesas do mês exibido. Ele não acumula o saldo anterior.

## Como ler os gráficos

Em **Gastos por categoria**, escolha **Rosca** ou **Barras**. O navegador lembra sua escolha. As duas visualizações mostram as despesas do mês selecionado, mesmo quando você filtra a lista de lançamentos.

- **Rosca** — o centro mostra o gasto total. Passe o mouse ou use Tab na legenda para consultar uma categoria. Toque na linha ou na fatia para manter o destaque. Toque novamente ou pressione Esc para voltar ao total.
- **Outras categorias** — quando há mais de seis categorias com gastos, a rosca reúne as que representam menos de 3% cada, desde que sejam pelo menos duas. Abra essa linha para ver cada valor.
- **Barras** — todas as categorias aparecem separadas, da maior para a menor. A maior despesa ocupa a largura toda. O percentual escrito indica a participação no total do mês.

No cartão **Saldo do mês**, as setas comparam receitas e despesas com o mês anterior. Uma variação inferior a 1% aparece como “igual”. Se o valor anterior era zero, a comparação fica oculta.

### Evolução de seis meses

Abaixo de **Metas do mês**, abra **Evolução (6 meses)**. O período termina no mês selecionado. Em cada par de barras, a da esquerda mostra as receitas e a da direita, as despesas.

Passe o mouse sobre um mês ou use Tab para consultar receitas, despesas e saldo abaixo do gráfico. Toque na coluna ou pressione Enter ou Espaço para navegar até aquele mês.

## Como registrar uma compra parcelada

1. Abra **+ Novo lançamento** ou **+ detalhes**. Selecione **Despesa** e deixe **Repetir todo mês** desmarcado.
2. Informe o valor, a categoria e a data da primeira parcela.
3. Em **Parcelas**, escolha de 2 a 48. Deixe em 1 para uma despesa à vista.
4. Escolha o que o valor representa, confira a prévia e toque em **Salvar lançamento**.

| Se você digitar R$ 100,00 em 3 vezes | Parcelas | Total da compra |
| --- | --- | --- |
| **Total da compra** (padrão) | R$ 33,34 + R$ 33,33 + R$ 33,33 | R$ 100,00 |
| **Valor de cada parcela** | 3 × R$ 100,00 | R$ 300,00 |

O app distribui os centavos restantes pelas primeiras parcelas e cria todas de uma vez. Use as setas para conferir os próximos meses. A marca **2/3** ao lado da categoria indica a segunda de três parcelas.

Se o dia escolhido não existir em um mês, a parcela cai no último dia daquele mês. A próxima volta ao dia original quando possível. Uma compra em quatro vezes iniciada em 31/01/2027 vence em 31/01, 28/02, 31/03 e 30/04.

- Para corrigir ou excluir **uma parcela**, use **Editar** ou **Excluir** na lista. As demais continuam iguais.
- Para apagar **a compra inteira**, abra **Editar** em uma das parcelas, toque em **Excluir todas as parcelas** e confirme. **Essa exclusão não pode ser desfeita.**

## Como buscar lançamentos

Em **Buscar lançamentos**, digite parte da descrição, uma categoria ou um valor. Por exemplo, `cafe 45,90` encontra “Café” de R$ 45,90. A busca ignora acentos e maiúsculas e exige todos os termos digitados.

Abra **Filtros** para combinar categoria e tipo. Por padrão, a busca acompanha o mês selecionado. Marque **Buscar em todos os meses** para pesquisar todo o histórico. Use **Limpar** ou pressione **Esc** no campo de busca para zerar tudo.

O resumo da lista mostra a quantidade de resultados e o saldo deles, mesmo quando só aparecem os 300 mais recentes. O saldo e o gráfico no topo continuam mostrando o mês selecionado.

## Metas do mês

Abra **Metas do mês** logo abaixo da lista de lançamentos. Clique em **Definir meta**, selecione uma categoria de despesa, digite o limite mensal em reais e salve. O mesmo limite vale para todos os meses. O gasto considera apenas o mês selecionado, mesmo durante uma busca em todo o histórico.

O traço vertical marca 80% do limite. Com uma meta de R$ 800 em Alimentação, por exemplo, R$ 640 gastos representam 80%. O aviso **Atenção** aparece de 80% a 100%. Acima de 100%, **Estourou** indica quanto passou do limite. A barra para em 100% e o percentual continua aumentando. Use **Editar** para ajustar o limite ou **Remover** para deixar de acompanhar a categoria.

## Categorias personalizadas

Em **Categorias**, escolha **Despesas** ou **Receitas**.

- **Criar** — selecione **Nova categoria**, digite um nome com até 24 caracteres e toque em **Adicionar**. Nomes antigos mais longos continuam válidos até você renomeá-los.
- **Renomear** — selecione a categoria, altere o nome e toque em **Renomear**. O histórico, as regras e a meta acompanham a mudança.
- **Excluir** — se a categoria estiver em uso, confira quantos lançamentos e regras passarão para **Outros** e se alguma meta será removida. Cancele para manter tudo como está. Categorias sem uso são excluídas imediatamente.

**Outros** é uma categoria padrão de despesas e receitas. Ela não pode ser renomeada nem excluída. Se faltar em um backup antigo, o app a recria automaticamente.

A bolinha ao lado da categoria de despesa mostra sua cor no gráfico. Renomear ou excluir uma categoria preserva as cores das demais. Depois de usar as 12 cores da paleta, o app reutiliza a menos frequente.

## Como corrigir ou desfazer

- Use **Editar** para ajustar um lançamento. Se mudar o mês da data, o lançamento passa para a lista daquele mês.
- Na lista de lançamentos ou de regras recorrentes, **Excluir** remove o item imediatamente. Você tem cerca de **6 segundos** para tocar em **Desfazer**. Se excluir dois itens em sequência, só poderá desfazer a última exclusão.

## Como repetir um lançamento todo mês

Em **+ Novo lançamento**, marque **Repetir todo mês**. A data define o mês inicial. Escolha o dia da repetição e salve. Se escolher o dia 31, por exemplo, em abril o lançamento ficará no dia 30.

O app gera o lançamento do mês atual ao abrir e preenche os meses anteriores quando você os visita, a partir do início da regra. As regras recorrentes só geram lançamentos até o mês atual.

- Em **Lançamentos**, editar ou excluir afeta apenas aquela ocorrência.
- Em **Recorrentes**, editar a regra altera as próximas ocorrências e a do mês atual, se ela ainda não tiver sido editada manualmente. Excluir a regra mantém os lançamentos já gerados.

## Backup e troca de aparelho

Os dados ficam no navegador, sem sincronização automática. Limpar os dados do navegador ou mudar o arquivo de lugar pode fazer o histórico deixar de aparecer.

| Botão no rodapé | Quando usar |
| --- | --- |
| **Exportar backup** | Para guardar um arquivo JSON com lançamentos, regras, categorias, cores, metas e últimas categorias usadas. |
| **Importar backup** | Para restaurar o JSON neste aparelho ou levar os dados para outro. |
| **Exportar CSV** | Para consultar os lançamentos de todos os meses em uma planilha. O MeuBolso não importa CSV. |

### Quando fazer backup

O rodapé mostra a data da última exportação JSON neste navegador. Se houver lançamentos ou regras, o app exibe um lembrete quando você ainda não fez backup ou quando passaram pelo menos 30 dias desde a última exportação.

- **Exportar agora** baixa o arquivo JSON e atualiza a data no rodapé.
- **Depois** adia o lembrete por sete dias.

Exportar CSV ou importar um backup não altera essa data. A data e o adiamento ficam apenas no navegador de origem.

### Como restaurar ou trocar de aparelho

O MeuBolso 1.8 preserva as parcelas e as cores das categorias no backup JSON de formato 2 e aceita backups antigos dos formatos 1 e 2. Restaurar um backup sem metas deixa a lista de metas vazia.

Para trocar de aparelho, exporte o backup na origem, transfira o arquivo JSON de forma privada e abra o MeuBolso 1.8 no destino. Toque em **Importar backup**, escolha o JSON e confira as quantidades de lançamentos e regras.

**Ao confirmar, o backup substitui todos os dados do destino.** Se quiser preservar o que já está lá, exporte outro backup antes de importar. Arquivos inválidos são recusados sem alterar o histórico. Guarde os arquivos financeiros em local privado, fora do GitHub.

## Como atualizar

1. Na versão antiga, use **Exportar backup** se disponível. Se houver apenas **Exportar CSV**, guarde a planilha para consulta.
2. Feche a aba antiga. Extraia o ZIP da nova versão em uma pasta separada.
3. Copie apenas o novo `index.html` para a pasta original, substituindo o antigo sem alterar o nome.
4. Abra o arquivo no mesmo navegador e perfil. Confira o histórico e faça um backup JSON.

Se você veio da versão 1.0, a primeira gravação converte os dados automaticamente. Depois disso, a versão 1.0 não consegue ler o novo formato.
