## 1. Les tests unitaires :  

Les classes de tests unitaires doivent être suffixées de la manière suivante `MaClasseTest.java` afin d'être bien gérées par le plugin surefire.  

### Easymock :  

Le framework de test EasyMock permet de simuler le comportement d'un objet.  
Exemple :  
On teste une méthode de `ClientService` qui passe un appel à `ClientDao`, mais on veut pas appeler le DAO dans notre test (soit parce qu’il n'est pas encore codé, soit pour éviter de requêter sur notre base de données). On va donc construire un mock de notre DAO et définir son comportement.

    @RunWith(EasymockRunner.class) // utiliser le runner Easymock pour que les dépendances soient injéctées
    public class ClientServiceTest(){

      @TestSubject // la classe à tester
      private ClientService service;

      @Mock // la classe à mocker
      private ClientDao daoMock;

      @Test
      public void maClasseTest(){
        // on définit le comportement de chacunes des méthodes du mock
        expect(daoMock.findAll()).andReturn(/*une liste d'objets à définir */);
        daoMock.create();
        expectLastCall();

        // on joue le mock
        replay(daoMock);

        // on peut ensuite appeler la méthode à tester et écrire les assertions
      }

    }  

Si une méthode de mock possède un type de retour, on utilisera `expect().andReturn()`, dans le cas contraire, on utilisera `expectLastCall()` juste après l'appel de la méthode.