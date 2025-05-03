# 03: Repository

```java
package repository;

import io.github.gabrielmmoraes1999.db.DBRepository;
import io.github.gabrielmmoraes1999.db.annotation.Param;
import io.github.gabrielmmoraes1999.db.annotation.Query;
import entity.Produto;
import java.util.List;
import java.util.Map;

public interface ProdutoRepository extends DBRepository<Produto, Integer> {

    List<Produto> findByIdEmpresa(Integer idProduto);

    @Query(entity = false, value = "SELECT ID_PRODUTO FROM PRODUTO")
    List<Integer> findListId();

    @Query(entity = false, value = "SELECT MIN(ID_PRODUTO) FROM PRODUTO")
    Integer fistId();

    @Query(entity = false, value = "SELECT MAX(ID_PRODUTO) FROM PRODUTO")
    Integer lastId();
}

```