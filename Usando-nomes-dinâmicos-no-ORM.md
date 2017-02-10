Como usar tabelas dinâmicas com Doctrine:

    class MessagesX {
       /**
        * MessagesX
        *
        * @Table(name="MOS_")
        * @Entity
        */


        //..... properties and setters/getters....

        private $_tableName = null;

        public function getTableName() {
            return $this->_tableName;
        }

        public function setTableName($tableName) {
            $this->_tableName = $tableName;
           return $this;
        }

       public function loadClassMetadata(LoadClassMetadataEventArgs $eventArgs)
       {
          $classMetadata = $eventArgs->getClassMetadata();

          $table = $classMetadata->table;
          $table['name'] = 'MOS_'.$this->getTableName();
         $classMetadata->setPrimaryTable($table);
       }


       public static function getContentXMEssages($tableName) 
      {
           $em = \Helper_Doctrine::em();
           $table = new \AppBundle\Entities\MessagesX();
           $table->setTableName($tableName);
           $evm = $em->getEventManager();
           $evm->addEventListener(\Doctrine\ORM\Events::loadClassMetadata, $custTable);

           //get the table info
           $query = $em->createQuery(
          'SELECT w
                 FROM \AppBundle\Entities\MessagesX w
           ';
           $results = $query->getResult();

           $evm->removeEventListener(\Doctrine\ORM\Events::loadClassMetadata, $custTable);
           $em->flush();

          return $results;
       }

    }
