
## Índice

| Página | Conteúdo |
|--------|----------|
| [Autenticação (JWT)](https://github.com/scieloorg/scielo-tools/wiki/Autentica%C3%A7%C3%A3o-(JWT)) | Obter token, refresh, header Bearer, sessão Wagtail, exemplos curl |
| [API REST — referência completa](https://github.com/scieloorg/scielo-tools/wiki/API-REST-%E2%80%94-refer%C3%AAncia) | Todos os endpoints, corpos, respostas, erros e exemplos curl (GET/POST) |

---

## Começar rápido (API)

```bash
# 1) Obter JWT
curl -s -X POST "https://tools-hml.scielo.org/api/v1/auth/token/" \
  -H "Content-Type: application/json" \
  -d '{"username":"SEU_USUARIO","password":"SUA_SENHA"}'

# 2) Marcar referências (texto)
curl -s -X POST "https://tools-hml.scielo.org/api/v1/reference/" \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"references":["Smith J. Nature. 2024;600:1-10."],"type":"json"}'

# 3) Marcar referências a partir de DOCX
curl -s -X POST "https://tools-hml.scielo.org/api/v1/reference/docx/" \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -F "file=@artigo.docx" \
  -F "type=jats"
```

Detalhes e mais exemplos: [Autenticação](autenticacao.md) · [API REST](api-rest.md)

---
