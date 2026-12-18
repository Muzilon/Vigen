# QA — Identidade visual + armazenamento R2

Veredito: **aprovado com ressalvas**, sem Alto. tsc limpo, lint 0 erros, vitest 738/738 em banco novo.
OK: isolamento por prefixo `empresas/<id>/` (sem traversal, CHECK no banco), nome do objeto gerado no servidor, Content-Type fixo, URL ≤ 300 s só para Administrador, SDK só em infra/, segredos fora de log, permissão só Administrador com versão, contraste WCAG correto, migração aditiva, telas inalteradas.

## Médios
- M1 limite de 1 MB depende de Content-Length; sem ele o corpo inteiro é lido.
- M2 erros do R2 (AccessDenied, NoSuchBucket) viram "indisponível" sem diagnóstico.
- M3 tela com estilos inline e grade fixa (fora dos tokens; risco em 390 px).

## Baixos
B1 URL assinada sem ResponseContentType/Disposition; B2 arquivo órfão em conflito de versão; B3 falso positivo de "<svg"; B4 imagem corrompida pode quebrar o Excel (falta try/catch); B5 versão ausente vira 0.

Decisão pendente do Eric: reprocessar a logo (remover EXIF) com sharp.

## Correções e publicação
M1, M2, M3, B1, B2, B4, B5 corrigidos; vitest 743/743, build, Playwright (inclui 390 px). B3 e reprocessamento EXIF pendentes.
Publicado: commit 3375b32, deploy dpl_HWLGbh5M1vaQJLH75mqoJhVTbz1y READY. R2 real ainda não testado.

Publicado: commit 50f46b3 (logo reprocessada com sharp), deploy dpl_GwG4W9vWFbqxt1Fff9EU1TjtTJuN READY. Logos enviadas antes continuam com metadados.
