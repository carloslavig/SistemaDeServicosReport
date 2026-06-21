# SistemaDeServicosReport
Sistema desktop de controle de serviços (instalação, manutenção, retenção, retirada de equipamentos e pós-venda) com dashboard, relatórios e exportação em PDF/Excel. Feito com Tauri (Rust) + banco SQLite local.

# Central de Serviços — NetFibra

Aplicativo desktop para registrar e acompanhar os serviços realizados por uma equipe de campo (Instalação, Manutenção, Retenção, Retirada de Equipamentos e Pós-venda).

## Funcionalidades
- Dashboard com indicadores do dia/semana/mês e gráficos (barras, pizza, evolução)
- Lançamento de serviços com formulário adaptável por tipo
- Cadastro e gestão de colaboradores
- Relatórios diário, semanal e mensal, com exportação em PDF e Excel
- Banco de dados 100% local (SQLite) — sem depender de servidor ou nuvem

## Tecnologias
- [Tauri 2](https://tauri.app/) (Rust)
- SQLite (via `rusqlite`)
- HTML/CSS/JS puro no frontend
- `printpdf` e `rust_xlsxwriter` para exportação de relatórios

## Como rodar localmente
Veja o `README.md` dentro da pasta do projeto para o passo a passo de instalação (Node.js, Rust, e Microsoft C++ Build Tools).
