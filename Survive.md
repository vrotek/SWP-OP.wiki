# Survive

##  Description
Survive ist ein simples Textadventure in welchen man pro Tag eine Entscheidung treffen muss welche die 4 Faktoren des Überlebens beeinflusst: Menschen, Verteidigung, Glaube, Verpflegung

Der Spieler hat nun die Aufgabe diese 4 Werte so zu verwalten, dass keiner auf 0 sinkt und das Spiel beendet. Er kann Geld verdienen welches im Shop gegen Prozente der 4 Überlebenswerte eingetauscht werden kann.

## Verwendete Patterns
In dem Spiel werden folgende Patterns verwendet

| Patterns        | Ussage      |
| ------------- |:-------------|
| **Singeltonpattern**      | Wird verwendet um das Mehrmalige entstehen des GameManagers zu verhindern |
| **Statepattern**      | Wird verwendet um von den Zustand des Spiel zu steuern -> Vom Menu ins Spiel und bei Game Over       zum Endscreen      |
| **Commandpattern** | Wird verwendet um in Shop Prozente zu kaufen und diese wieder zu verkaufen      |

### Singeltonpattern
Das Singelton wird deshalb verwendet da es nicht möglich sein darf, dass es 2 Instanzen der GameManager Klasse geben kann, da dies zu Problemen in der Spiellogik führt und sich manche Zustände somit überschreiben. Es ist zumeist Good practise wenn bei Verwendung einer Klasse welche das Spiel leitet ein Singeltonpattern angewendet wird.

Neben dem GameManger gibt es auch den BoardManager welche teile der Spiellogik übernimmt welche nicht über Prefabs abgehandelt werden kann.

Es wird zudem noch eine Absicherung hinzugefügt fals sich aus irgendeinem Grund eine 2 Instance im Spiel befindet wird diese Zerstört. 

**GameManager**
```c#
public class GameManager : MonoBehaviour {
 public static GameManager instance = null;
    private Zustand state;
    void Awake()
    {
        
        if (instance == null)

            
            instance = this;

        
        else if (instance != this)

            
            Destroy(gameObject);

        
        DontDestroyOnLoad(gameObject);
    }

//Weiterer code hier...
}
```
Damit der GameManager zum Start des Spiels Initialisiert wird schreiben wir eine Klasse welche beim Starten des Spiels den GameManager Initialisiert wenn noch keiner vorhanden.

**Loader**
```c#
public class Loader : MonoBehaviour {

  
    public GameObject gameManager;          
    public Intro intro;


    void Awake()
    {
        
        if (GameManager.instance == null)

            
            Instantiate(gameManager);
            Instantiate(intro);
            
        
    }
}
```
### Statepattern
Dieses Pattern wird verwendet um zwischen den Scenen zu wechseln sobald der Spieler das Spiel started.

Statepatterns werden in Spielen oft zur Codierung von Ki's verwendet um Gegnerbehavior zu erstellen, welche zwischen verschiedenen Zuständen wechseln können. 

Wenn der Spieler started gehen wir über den StartState von Scene Start zur Hauptscene(Samplescene) und wenn einer der Überlebenswerte auf 0 sinkt wechesln wir über den LoseState zur End Scene.

**Zustand**
```c#
public class Zustand : MonoBehaviour {

    public virtual void GameAction()
    {

    }
    public virtual void ChangeScene()
    {

    }
}

```
**StartState**
```c#
public class StartState : Zustand {

    GameManager gameManager = GameManager.getInstance();

    public override void GameAction()
    {
        
        
        gameManager.setState(new StartState());
    }

    public override void ChangeScene()
    {
        SceneManager.LoadScene(1);
    }

  
}
```
**LoseState**
```c#
public class LoseState : Zustand {
    GameManager gameManager = GameManager.getInstance();

    public override void GameAction()
    {

        
        gameManager.setState(new LoseState());
        
    }

    public override void ChangeScene()
    {
        SceneManager.LoadScene(2);
    }
    
}
```
