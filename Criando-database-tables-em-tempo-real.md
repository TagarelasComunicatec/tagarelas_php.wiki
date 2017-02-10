Para criar tabelas em banco de dados em tempo real utilize a classe abaixo:

    class RepositoryAdmin extends EntityRepository {
          public function createTable()
          {
             $schemaTool = new SchemaTool($this->getEntityManager());
             $schemaTool->createSchema(
            [$this->getClassMetadata()]
          );    
     }

     /**
      * @param string $entityName Your entity full name like YourEntity::class    
      */
          public function createTableByEntity($entityName)
          {
             $schemaTool = new SchemaTool($this->getEntityManager());
             $schemaTool->createSchema(
                 [$this->getEntityManager()->getClassMetadata($entityName)]
          );    
      }

  }