# Nosso Sim | Gestão Financeira do Casamento 💍🤎💛

**Emanuely Colodete & Izabella Martins | 17 de novembro de 2029**

Página web pessoal para acompanhar as contribuições financeiras destinadas ao casamento, com visual clean nas cores **marrom-escuro e amarelo-dourado**.

## Objetivo

Arrecadar **no mínimo R$ 6.000,00 até 20/11/2027**, valor correspondente a **10% do orçamento estimado de R$ 60.000,00** para o casamento. A meta é um piso, não um teto: contribuições acima de R$ 6.000,00 continuam sendo contabilizadas.

## Funcionalidades

- **Painel principal:** total arrecadado, percentual da meta, valor restante e excedente.
- **Contribuições individuais:** totais e percentuais de Emanuely e Izabella.
- **Contagem regressiva:** dias até 20/11/2027 e até o casamento em 17/11/2029.
- **Registro de contribuições:** pessoa, valor, data e descrição opcional.
- **Extrato:** histórico de registros, ordenado por data, com exclusão mediante confirmação.
- **Última atualização:** horário do registro mais recente disponível.
- **Exportação CSV:** download do extrato para consulta no Excel.
- **Persistência local:** contribuições armazenadas no `localStorage` do navegador.
- **Layout responsivo:** adaptado a computadores e celulares.

## Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura da página |
| CSS3 | Estilização e responsividade |
| JavaScript | Cálculos, formulários, extrato e exportação |
| localStorage | Armazenamento no navegador |

Não requer Python, bibliotecas externas, instalação de dependências nem servidor para uso local.

## Como executar

1. Salve o código completo como `casamento.html` (ou utilize o nome do arquivo HTML existente).
2. Abra o arquivo no **Google Chrome** ou **Microsoft Edge**.
3. Escolha quem contribuiu, informe valor, data e, opcionalmente, uma descrição.
4. Clique em **Registrar contribuição**.
5. Acompanhe o painel e o extrato atualizados automaticamente.

Para editar o código, abra o HTML no **Visual Studio Code**, faça as alterações e salve. Atualize a aba do navegador para visualizar o resultado.

## Regras de negócio

| Indicador | Cálculo |
|---|---|
| Total arrecadado | Soma das contribuições de ambas |
| Total individual | Soma das contribuições da pessoa |
| Percentual da meta | `(total / 6000) × 100` |
| Falta arrecadar | `máximo(0, 6000 - total)` |
| Excedente | `máximo(0, total - 6000)` |
| Participação individual | `(total individual / total geral) × 100` (0% se total geral for zero) |
| Dias restantes | Diferença entre a data atual e a data-alvo, limitada a zero |

A barra visual atinge 100% ao alcançar a meta; o percentual textual e o valor excedente continuam refletindo arrecadações superiores a R$ 6.000,00.

## Identidade visual

A composição mantém cabeçalho centralizado, card de arrecadação em destaque, contagens regressivas, indicadores individuais, formulário e extrato. Na personalização mais recente:

- **Fundo:** marrom-escuro `#432718`.
- **Textos e destaques:** amarelo `#f5df83`.
- **Cards:** marrom intermediário `#513321`.
- **Bordas:** dourado `#d9bc75`.
- **Botões principais:** amarelos com texto marrom.

> **Atenção:** mantenha apenas **um** bloco de personalização de cores no final do `<style>`. Exclua versões anteriores do bloco para evitar conflitos. Não altere o HTML ou o JavaScript apenas para mudar a paleta.

## Exportação e backup

O botão **Exportar CSV** gera um arquivo `extrato_casamento.csv` com as contribuições registradas. O arquivo usa separador `;`, adequado à abertura em configurações brasileiras do Excel.

**Recomendação:** exporte o extrato periodicamente e guarde uma cópia de segurança. A exportação é um backup consultável, mas a versão atual **não possui função de importar o CSV** para restaurar os dados automaticamente.

## Limitações importantes

- Os dados ficam salvos **somente no navegador e perfil em que foram inseridos**. Outro dispositivo não verá os mesmos lançamentos automaticamente.
- Limpar dados do site, usar navegação privada ou mudar de navegador pode fazer o histórico ficar indisponível.
- Não há autenticação, sincronização em nuvem ou banco de dados compartilhado.
- O sistema é um **controle de aportes**, não uma conta bancária nem uma integração de pagamentos.
- Excluir um lançamento remove seu valor dos totais.
- A data da última atualização reflete o registro mais recente disponível; não é uma trilha de auditoria completa das edições e exclusões.

## Estrutura do projeto

```text
casamento/
├── casamento.html   # Página completa (HTML, CSS e JavaScript)
└── README.md        # Documentação do projeto
```

## Evoluções possíveis

- Sincronização entre os celulares de Emanuely e Izabella por meio de um banco de dados compartilhado.
- Login individual e histórico auditável de alterações.
- Importação e restauração de backup CSV.
- Gráficos mensais, metas intermediárias e previsão de arrecadação.
- Hospedagem segura para acesso por link.

---

**Projeto pessoal:** Gestão Financeira do Casamento Emanuely Colodete & Izabella Martins 2029.  
**Última atualização deste README:** 11/12/2026.
