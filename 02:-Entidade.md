# 02: Entidade

Anotações necessárias para criar uma entidade:
* Table
* PrimaryKey
* Column

```java
package entity;

import io.github.gabrielmmoraes1999.db.annotation.Column;
import io.github.gabrielmmoraes1999.db.annotation.PrimaryKey;
import io.github.gabrielmmoraes1999.db.annotation.Table;

@Table(name = "PRODUTO")
public class Produto {

    @PrimaryKey
    @Column(name = "ID_PRODUTO")
    private Integer idProduto;

    @Column(name = "NOME")
    private String nome;

    @Column(name = "VALOR")
    private java.math.BigDecimal valor;

    public Produto() {
    }

    public Integer getIdProduto() {
        return idProduto;
    }

    public void setIdProduto(Integer idProduto) {
        this.idProduto = idProduto;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public java.math.BigDecimal getValor() {
        return valor;
    }

    public void setValor(java.math.BigDecimal valor) {
        this.valor = valor;
    }
}
```
