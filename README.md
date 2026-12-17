# DP + RH — Departamento Pessoal e Recursos Humanos

Solução completa de **Departamento Pessoal + RH** em **HTML, CSS e JavaScript**, com visual profissional em **azul claro e preto**. Funciona em um único arquivo (`index.html`), sem instalação e sem servidor.

## Como abrir

1. Baixe e extraia o ZIP.
2. Abra o arquivo `index.html` no navegador.
3. Use o menu lateral para acessar os módulos.
4. Os dados de exemplo já vêm carregados e podem ser editados ou restaurados.

Também é possível publicar o `index.html` no GitHub Pages ou em qualquer hospedagem estática.

## Módulos

### Dashboard
- Funcionários ativos
- Folha bruta mensal
- Custo estimado da empresa
- Férias programadas
- Presença do dia
- Distribuição por departamento
- Resumo financeiro
- Próximas férias

### Funcionários
- Cadastro, edição e exclusão
- Matrícula, nome, e-mail, telefone, cargo, departamento, salário, admissão, cidade, carga horária e status
- Busca e filtros por departamento/status
- Tempo de empresa calculado automaticamente
- Exportação CSV e Excel

### Cargos e departamentos
- Cadastro e exclusão de departamentos
- Cadastro e exclusão de cargos
- Salário-base de referência por cargo
- Quantidade de pessoas e custo por área
- Proteção contra exclusão de cargo/departamento em uso

### Folha de pagamento
- Salário bruto
- INSS progressivo estimado
- IRRF simplificado estimado
- Salário líquido
- FGTS patronal de 8%
- Custo total por funcionário e da empresa
- Exportação CSV e Excel

> A folha é uma estimativa demonstrativa. Antes de realizar pagamentos, valide regras vigentes, convenção coletiva, benefícios, horas extras, dependentes e demais verbas com a contabilidade.

### Férias
- Programação por funcionário
- Data inicial, final e quantidade de dias
- Status: pendente, aprovada, em andamento, concluída ou cancelada
- Abono pecuniário
- Observações
- Alerta de conflito de período
- Exportação CSV

### Controle de ponto
- Registro de entrada e saída com um clique
- Horas trabalhadas calculadas
- Histórico recente
- Presença do dia no dashboard
- Exportação CSV

### Relatórios
- Custo por departamento
- Indicadores de pessoas
- Salário médio
- Tempo médio de empresa
- Ranking salarial
- Impressão de relatório
- Exportação de funcionários, folha, férias e ponto

## Tecnologias

- HTML5
- CSS3 responsivo
- JavaScript puro
- `localStorage` para persistência no navegador
- CSV e Excel (`.xls`) gerados no navegador

## Estrutura

```text
sistema-rh/
├── index.html
├── README.md
└── previa-sistema-rh.png
```

## Dados e segurança

Nesta versão front-end, os dados ficam salvos apenas no navegador do usuário, via `localStorage`. Não há envio para servidor.

Para uso real por vários usuários, o próximo passo é conectar o sistema a uma API com:

- autenticação e controle de permissões;
- banco de dados;
- criptografia de senhas;
- backup automático;
- trilha de auditoria;
- regras oficiais e atualizadas de folha, ponto e férias;
- adequação à LGPD.

## Personalização

As cores principais estão nas variáveis CSS no início do `index.html`:

```css
:root {
  --navy: #050505; /* preto */
  --blue: #0284c7;
  --cyan: #38bdf8; /* azul claro */
  --bg: #eaf6ff;
}
```

Altere essas variáveis para adaptar o sistema à identidade visual da empresa.

---

Desenvolvido por **Francis da Silva** — Full Stack Developer & Designer.
