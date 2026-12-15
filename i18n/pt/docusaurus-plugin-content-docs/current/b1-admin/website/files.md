---
title: "Arquivos"
description: "Envie, navegue e gerencie imagens e documentos do site da sua igreja no B1 Admin, incluindo a vinculação de armazenamento externo para mais espaço."
---

# Arquivos

<div class="article-intro">

A página Arquivos é o repositório central de todas as mídias e documentos usados no site da sua igreja. A partir daqui você pode enviar, navegar e gerenciar cada imagem, documento e arquivo de mídia que o seu site precisa.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Conclua a [Configuração inicial](./initial-setup.md) do seu site
- Otimize as imagens antes de enviá-las, para carregamentos de página mais rápidos
- Prepare os seus arquivos em formatos comuns para a web (PNG, JPG, PDF etc.)

</div>

## Enviando arquivos {#uploading-files}

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Site** e clique em **Arquivos**.
2. Clique em **Enviar arquivos** no topo da página, ou em **Escolher arquivo** no painel **Enviar arquivos** à direita, e selecione um ou mais arquivos do seu computador.
3. Os arquivos são enviados assim que você os seleciona, um após o outro (uma barra de progresso mostra o arquivo que está sendo enviado), e aparecem na tabela de arquivos. Se um falhar, por exemplo porque o armazenamento está cheio, o envio para ali, com o nome do arquivo e o motivo; os arquivos já enviados continuam na tabela e os restantes continuam listados para que você possa tentar novamente. Um único arquivo pode ter até 25 MB; um arquivo maior é recusado com um erro de envio.

O painel Enviar arquivos também mostra quanto espaço de armazenamento você está usando. São fornecidos 100 MB gratuitamente; quando eles acabam, os botões de envio ficam ocultos até que você exclua arquivos ou adicione espaço. Para obter mais, vincule o seu próprio Google Drive, Dropbox ou bucket compatível com S3 em **Configurações**, na seção **Armazenamento de arquivos**. Os arquivos então vão para a sua conta vinculada, e o painel mostra **Armazenado na sua conta vinculada**.

:::tip
Para melhores resultados, otimize as imagens antes de enviá-las. Tamanhos de arquivo menores ajudam o seu site a carregar mais rápido para os visitantes. Ferramentas como TinyPNG ou Squoosh podem comprimir imagens sem perda de qualidade perceptível.
:::

## Navegando pelos arquivos {#browsing-files}

A tabela de arquivos lista todos os arquivos enviados, com o **Nome** e o **Tamanho**. Clique no nome de um arquivo para abri-lo em uma nova aba. Dê aos arquivos nomes claros e descritivos antes de enviá-los, para que a sua equipe os encontre rapidamente.

## Usando arquivos no seu site {#using-files-on-your-website}

1. Localize o arquivo na tabela de arquivos.
2. Clique em **Copiar link** para copiar o URL do arquivo (o botão muda para **Link copiado**). Você pode colar esse URL em elementos de imagem, links de download ou em qualquer outro lugar que aceite o URL de um arquivo.
3. Os arquivos enviados aqui ficam disponíveis para uso em todas as páginas e blocos de conteúdo do seu site.

:::info
Ao criar páginas em [Gerenciando páginas](./managing-pages.md), você pode referenciar qualquer arquivo enviado aqui pelo seu URL. Isso mantém toda a sua mídia organizada em um único local central.
:::

## Excluindo arquivos {#deleting-files}

1. Localize o arquivo que deseja remover na tabela de arquivos.
2. Clique em **Excluir** ao lado dele e confirme para removê-lo permanentemente da sua biblioteca.
3. Certifique-se de que o arquivo não está sendo usado em nenhuma página antes de excluí-lo, pois isso quebrará os links ou imagens que o referenciam.

:::warning
Arquivos excluídos não podem ser recuperados. Confira duas vezes se o arquivo não está mais em uso em nenhuma página antes de removê-lo.
:::

## Próximos passos {#next-steps}

- [Gerenciando páginas](./managing-pages.md) -- Adicione os arquivos enviados às páginas do site
- [Aparência](./appearance.md) -- Personalize o tema visual do seu site
