## Histórico de Revisão
| Data | Versão | Descrição | Autor |
|----|------|-------------------------------|-----------|
| 13/05/2018 | 0.1 | Padrões de Projeto e Padrões Aplicados | Stéfane Souza |
| 18/06/2018 | 0.2 | Atualização de padrões de projetos aplicados: Singleton | Lucas S. Souza|
| 18/06/2018 | 0.3 | Adição do padrão State em LevelStateMachine | Lucas S. Souza |
| 18/06/2018 |0.4 | Justificativa dos padrões | Lucas S. Souza |

# 0. Padrões de Projeto
<p align ="justify"> Um padrão de projeto nomeia, abstrai e identifica os aspectos-chave de uma estrutura de projeto comum para torná-la útil para a criação de um projeto orientado a objetos reutilizável. O padrão de projeto identifica as classes e instâncias participantes, seus papéis, colaborações e a distribuição de responsabilidades. Cada padrão de projeto focaliza um problema ou tópico particular de projeto orientado a objetos.  </p>

Existem padrões:  

* Criacionais  
* Estruturais  
* Comportamentais  

## Padrões Aplicados

### 1. Singleton: Nas classes Player, ScoreScreen, ResultScreen

O padrão singleton foi utilizado nas classes Player, ScoreScreen e ResultScreen pois cada um destes objetos não é deletado do jogo e não necessita mais de uma criação. Isso acontece pois cada um deles muda somente de estado dentro do sistema.

### Exemplo: Classe Score


```javas

//Trecho de Implementação do Singleton em ScoreScreen

public class ScoreScreen extends Level {

	private static boolean result = true;
	private Font font = new Font("Verdana", Font.BOLD, 25);
	private Font fontResult = new Font("Verdana", Font.BOLD, 40);
	private static ScoreScreen instanceScoreScreen = null;
	private static String previousScenario = null;
	private static String nextScenario = null;
	private static String nextScreen = null;
	private static Score score = null;
	private static int scoreIndex = 0;

	private int resultPosition = 0;
	
	private ScoreScreen(Window gameWindow) {

		window = gameWindow;
		scenarioName = "ScoreScreen";
		background = new GameImage("src//recursos//sprite//lousa.jpeg");
		
	}

	public static ScoreScreen getScoreScreenInstance(Window gameWindow){
		
		if(instanceScoreScreen == null) {
			
			instanceScoreScreen = new ScoreScreen(gameWindow);
			return instanceScoreScreen;
		} else {
			return instanceScoreScreen;
		}
		
	}

```

### 2. Template Method: TemplateCollectLevel

O template method foi utilizado na TemplateCollectLevel pois facilita na formalização do comportamento da CollectLevel já que define o passo-a-passo do level.

### Exemplo:
```
package game;

public abstract class TemplateCollectLevel extends Level {
	
	public final void initializeLevel() {
		initializeKeyboard();
		drawObjects();
		updateScenario();
	}

	public abstract void createBackground(String imagePath);
	
	public abstract void createObject(GameObject obj);
	
	public abstract void createTime(int hour, int minute, int second, int x, int y, Boolean crescentTime);
	
	public abstract void defeatScenario(String nextScenario);
	
	public abstract void winScenario(String nextScenario);
	
	public abstract void initializeKeyboard();
	
	public abstract void updateScenario();
	
	public abstract void drawObjects();

	public abstract void enemySpawn(GameObject enemy);
	
}

```

### 3. Strategy: Enemy

O Strategi foi utilizado em Enemy pois cada inimigo possui uma estratégia diferente de funcionamento dentro do jogo.

### Exemplo:
```
package game;

import jplay.Window;

public class Enemy extends GameObject {
	
	public Enemy(int x, int y, String spritePath, int spriteDivision, GameObjectType objtype) {
		super(x, y, spritePath, spriteDivision, objtype);
		// TODO Auto-generated constructor stub
	}

	public static String enemyType;
	public static int damage;
	private int lifePoints;
	private double speed = 0.2;
	public EnemyReacts reactionType;
		
	public String getEnemyType() {
		return enemyType;
	}

	public void setEnemyType(String enemyType) {
		Enemy.enemyType = enemyType;
	}

	public int getDamage() {
		return damage;
	}

	public void setDamage(int damage) {
		Enemy.damage = damage;
	}

	public int getLifePoints() {
		return lifePoints;
	}

	public void setLifePoints(int lifePoints) {
		this.lifePoints = lifePoints;
	}

	public double getSpeed() {
		return speed;
	}

	public void setSpeed(double speed) {
		this.speed = speed;
	}

	public EnemyReacts getReactionType() {
		return reactionType;
	}

	public void setReactionType(EnemyReacts reactionType) {
		this.reactionType = reactionType;
	}
	
	public String verifyReaction() {
		return reactionType.reaction();
	}
	
	//Permite mudar a reacao de um inimigo dinamicamente em tempo de execucao
	public void setReaction(EnemyReacts newReaction) {
		reactionType = newReaction;
	}

	public static Enemy getEnemyInstance(int posX, int posY, String spritePath, int spriteDivision, Window gameWindow) {
		// TODO Auto-generated method stub
		return null;
	}
	
}

```

### 4. Estate: Na classe LevelStateMachine

Permite a um objeto alterar seu comportamento quando o seu estado interno muda. O objeto parecerá ter mudado sua classe.

### Exemplo: Classe LevelStateMachine

```
public class LevelStateMachine {

	private ArrayList<Scenario> scenarios = new ArrayList<Scenario>();
	private String actualScene;
	
	public void addScenario(Scenario scene) {
		
		scenarios.add(scene);
	}
	
	public void removeScenario(String scenarioName) {
		
		for( Scenario scene : scenarios) {
		
			if(scene.getScenarioName() == scenarioName) {
				scenarios.remove(scene);
			}
			
		}
		
	}
	
	public void run(String sceneName) {
		
		this.actualScene = sceneName;
		
		for( Scenario scene : scenarios) {
			
			if(sceneName == scene.getScenarioName()) {
				
				this.actualScene = scene.runScenario();
				this.run(actualScene);
			
			}
			
		}
		
		System.out.println("SCENARIO NOT FOUND!");
		
	}
}
```

## 5. Referências Bibliográficas
> Gamma, E., Helm, R., Johnson, R., Vlissides, J. Design Patterns: Elements of Reusable Object-Oriented Software. Addison Wesley, 2010.