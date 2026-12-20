# ADR-001: Monolito Laravel com Blade, sem front-end separado

## Status
Accepted

## Data
2019-04-01

## Contexto
A Horalis nasceu como um MVP de três meses para três clínicas parceiras, com prazo inegociável (a primeira mensalidade começa a contar em julho de 2019). A recepção e os profissionais usariam o painel pelo navegador; os pacientes não acessariam o sistema, apenas receberiam lembretes por e-mail. O tempo era curto demais para aprender uma nova stack ou manter dois projetos (API + front-end).

## Opções consideradas

1. **Monólito PHP/Laravel com Blade** (escolhido)
   - O time (Rafael Lima e Juliana Prado) domina PHP e Laravel.
   - Telas renderizadas no servidor, sem build de JavaScript.
   - Um único projeto para manter, dentro do prazo de três meses.

2. **Back-end em Node.js com SPA em React** (descartada)
   - Ninguém do time tem experiência real com essa combinação.
   - O prazo do MVP não comporta a curva de aprendizado.
   - Rafael comentou que pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora.

## Decisão
Construir um monólito em PHP com Laravel, telas renderizadas no servidor em Blade, sem front-end separado. Banco PostgreSQL. Hospedagem em uma VPS. Envio de e-mail pelo SMTP do provedor da VPS.

## Consequências

### Positivas
- Entrega dentro do prazo de três meses; MVP no ar em 01/07/2019 com as três clínicas parceiras.
- Time produtivo desde o primeiro dia, sem curva de aprendizado.
- Simplicidade operacional: um único repositório, branch `main` protegida, revisão de código entre Rafael e Juliana.

### Negativas
- O front-end está acoplado ao back-end; qualquer interface mais rica (ex.: app do paciente) exigirá uma API separada.
- A decisão de "rever no futuro" ficou registrada na ata, mas sem prazo nem responsável.

## Relações
Nenhuma relação com outras ADRs (decisão inicial).

## Evidências
- Commit: `c5c258b` (2019-04-01) — "projeto inicial (laravel 5.8)"
- Arquivo: `routes/web.php` (rotas Blade do painel)
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção "Stack e forma de construir o sistema": decidido monólito PHP/Laravel com Blade; alternativa Node/React descartada.

## Needs Input
Nenhum. O motivo da decisão está registrado na ata de kickoff.
