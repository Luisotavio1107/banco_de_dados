## Bancos estudos:
```mermaid
erDiagram
    clintes {
        int id PK
        varchar(30) nome
        varchar(50) sobre_nome
        int telefone
        varchar(13) cpf
    }

    venda {
        int id PK
        int id_cliente FK
        date dataCompra
        date dataVencimento
        date teste
    }

    clientes ||--0{ vendas:"conecta"
```
}