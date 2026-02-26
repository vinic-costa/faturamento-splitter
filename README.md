# Divisor de Faturamento CSV

Site estático simples para subir no GitHub e publicar no GitHub Pages ou Vercel.

## Arquivos
- `index.html`

## O que ele faz
- Lê um CSV separado por `;`
- Renomeia colunas conforme sua regra
- Valida as colunas de agrupamento
- Remove centros `AT26`, `AT34`, `AD34`, `AQ34`
- Ordena pelos campos de agrupamento
- Divide em `parte_1.csv`, `parte_2.csv`, etc.
- Baixa tudo em um único `.zip`

## Como subir no GitHub
1. Crie um repositório
2. Envie o `index.html`
3. Se quiser GitHub Pages:
   - Settings
   - Pages
   - Deploy from a branch
   - Branch: `main` / root
4. Se quiser Vercel:
   - Import Project
   - Selecione o repositório
   - Framework: Other
   - Deploy

## Observação importante
Como o processamento é feito no navegador, arquivos muito grandes podem consumir bastante memória do PC.  
Para o seu caso, isso costuma ser a forma mais simples porque evita backend.

## Personalizações mais comuns
Dentro do `index.html`, você pode alterar:
- `GROUP_COLUMNS`
- `FILTERED_CENTERS`
- `renameMap`
- valor padrão do limite em MB


## Nome do arquivo de entrada
O nome do arquivo é livre.  
Pode ser, por exemplo:
- `FATURAMENTO.csv`
- `meu_arquivo.csv`
- `base_final.csv`

O site **não depende do nome do arquivo**.  
Ele depende do **conteúdo do CSV**, especialmente:
- separador `;`
- colunas no layout esperado
- colunas necessárias para o rename e para o agrupamento
