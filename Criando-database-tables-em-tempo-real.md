Para criar tabelas em banco de dados em tempo real utilize a classe abaixo:

    class RepositoryAdmin extends EntityRepository {
          public function createTable($tableName)
          {
             $schemaTool = new SchemaTool($this->getEntityManager());
             $schemaTool->createSchema(
            [$this->getClassMetadata()]
          );    
     }

     /**
      * @param string $entityName Your entity full name like YourEntity::class    
      */
          public function createTableByEntity($tableName, $entityName)
          {
             $schemaTool = new SchemaTool($this->getEntityManager());
             if (! $this->checkTable ($tableName))
                  $schemaTool->createSchema(
                 [$this->getEntityManager()->getClassMetadata($entityName)]
          );    
      }
      /**
       * Verifica se a tabela existe
       *
       */ 
      public function checkTable($table)
      {
         $conn = Doctrine_Manager::connection();
         try { $conn->execute("DESC $table"); }
             catch (Exception $e) { return false; }
         return true;
      }
  }