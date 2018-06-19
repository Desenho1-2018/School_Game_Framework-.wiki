## Histórico de Revisão
| Data | Versão | Descrição | Autor |
|----|------|-------------------------------|-----------|
| 13/05/2018 | 0.1 | Padrões de Projeto e Padrões Aplicados | Stéfane Souza |
| 18/06/2018 | 0.2 | Correção de padrões de projetos aplicados: Singleton | Lucas S. Souza|

# 0. Padrões de Projeto
<p align ="justify"> Um padrão de projeto nomeia, abstrai e identifica os aspectos-chave de uma estrutura de projeto comum para torná-la útil para a criação de um projeto orientado a objetos reutilizável. O padrão de projeto identifica as classes e instâncias participantes, seus papéis, colaborações e a distribuição de responsabilidades. Cada padrão de projeto focaliza um problema ou tópico particular de projeto orientado a objetos.  </p>

Existem padrões:  

* Criacionais  
* Estruturais  
* Comportamentais  

## Padrões Aplicados

### 1. Singleton: Nas classes Player, Score, ResultScene
### Exemplo: Classe Score
```
package game;

import java.util.ArrayList;

public class Score {

	private ArrayList<String> scoreType = new ArrayList<String>();
	
	public void addScoreType(String type) {
		if(scoreType.size() <= 3) {
			scoreType.add(type);
		} else {
			System.out.println("The number maximum of the types of score is 4");
		}
	}
	
	public String getScoreType(int id) {
		return scoreType.get(id);
	}

}

```

### 2. Template Method: TemplateCollectLevel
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

## 5. Referências Bibliográficas
> Gamma, E., Helm, R., Johnson, R., Vlissides, J. Design Patterns: Elements of Reusable Object-Oriented Software. Addison Wesley, 2010.