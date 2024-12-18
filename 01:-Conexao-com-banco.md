# 01: Conexão com banco

Iniciar uma ou mais conexões com o banco

`Importante:` Realizar a importação da JDBC do banco de dados.

```java
import io.github.gabrielmmoraes1999.db.DataBase;

import java.sql.Connection;
import java.sql.SQLException;

public class Main {

    public static void main(String[] args) throws SQLException {
        //Cria uma conexão principal que irá ser usada por todos os repositórios
        DataBase.createConnection("jdbc:postgresql://localhost:5432/postgres", "postgres", "password");
        DataBase.disconnect();

        //Cria uma conexão que pode ser passada para um ou mais repositórios
        Connection conn = DataBase.getConnection("jdbc:postgresql://localhost:5432/postgres", "postgres", "password");
        DataBase.disconnect(conn);
    }
}
```

Para iniciar a Conexão utilize os parametros:
* URL
* Username
* Password