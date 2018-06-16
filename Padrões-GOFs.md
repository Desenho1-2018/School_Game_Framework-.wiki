## Histórico de Revisão
| Data | Versão | Descrição | Autor |
|----|------|-------------------------------|-----------|
| 13/05/2018 | 0.1 | Criação do documento | Stéfane Souza |
| 13/05/2018 | 0.2 | Adição do Iterator e Remoção do Observer | Mateus Vieira |

# 0. Padrões de Projeto
<p align ="justify"> Um padrão de projeto nomeia, abstrai e identifica os aspectos-chave de uma estrutura de projeto comum para torná-la útil para a criação de um projeto orientado a objetos reutilizável. O padrão de projeto identifica as classes e instâncias participantes, seus papéis, colaborações e a distribuição de responsabilidades. Cada padrão de projeto focaliza um problema ou tópico particular de projeto orientado a objetos.  </p>

Existem padrões:  

* Criacionais  
* Estruturais  
* Comportamentais  

# Criacional

## 1. Singleton 

### 1.1 Contexto
<p align ="justify"> No contexto do projeto, o padrão foi aplicado na classe Player assim criando apenas uma instância de jogador para ser usada e dando o acesso global a ela. 

### 1.2 Código
```
public class Player extends GameObject{

	private double speed = 0.3;
	private int direction = 3;
	private Keyboard playerKeyboard;
	private boolean isMoving = false;
	private static Player instancePlayer = null;
	private GameObjectType collisionType = null;
	
	
	
	private Player(int x, int y, String spritePath, int spriteDivision, Window gameWindow) { // parameters that set the player initial location
		
		super(x, y, spritePath, spriteDivision, GameObjectType.PLAYER); // img and frame number
		this.x = x; // setting the x and y to the passed cordinates
		this.y = y;
		this.setTotalDuration(2000); //millisecconds
		this.initializeKeyboard(gameWindow);
		
	}
	
	public void move(Window janela){
        // Código completo presente do projeto
	}

	private void initializeKeyboard(Window window){
	// Código completo presente do projeto
	}
	
	
	//metodo singleton
	public static Player getPlayerInstance(int posX, int posY, String spritePath,  int spriteDivision, Window gameWindow){
		
		if(instancePlayer == null) {
			
			instancePlayer = new Player(posX, posY, spritePath, spriteDivision, gameWindow);
			return instancePlayer;
		} else {
			instancePlayer.x = posX;
			instancePlayer.y = posY;
			return instancePlayer;
			
		}
		
	}

	
	public void setCollisionType(GameObjectType cType) {
		this.collisionType = cType;
	}
	
}
```

## 2. Builder

### 1.1 Contexto

<p align ="justify"> Separar a construção de um objeto complexo da sua representação de modo que o mesmo processo de construção possa criar diferentes representações.

### 1.2 Código

```
public interface NPCBuilder {
	
	public void buildNPCPontosVida();
	
	public void buildNPCDanoCausado();
	
	public NPC getNPC();

}
```

```
public class NPC extends CharacterParent implements NPCPlan{
	
	private int pontosVida;
	private int danoCausado;
	
	public NPC(int x, int y) {
		super(("src//recursos//sprite//zumbi.png"), 16); 
		this.x = x;
		this.y = y;
		this.setTotalDuration(2000);
		this.velocidade = 0.1;
	
	}
	
	public void perseguir(double x, double y){
		
		double range = 50;
		if(this.x > x && this.y <= y +range  && this.y >= y-range){
			moveTo(x,y, velocidade);
			if(direcao!= 1){
				setSequence(5, 8);
				direcao =1;
			}
			movendo = true;
			
		}
		else if(this.x <x && this.y <= y + range && this.y >= -range){
			moveTo(x,y, velocidade);
			if(direcao!= 2){
				setSequence(9,12);
				direcao =2;
				
			}
			movendo = true;
		}
		else if(this.y > y){
			moveTo(x,y, velocidade);
			if(direcao != 4){
				setSequence(13,16);
				direcao = 4 ;
			}
			movendo = true;
		}
		else if(this.y < y){//baixo
			moveTo(x,y, velocidade);
			if(direcao !=5){
				setSequence(1,4);
				direcao = 5;
			}
			movendo = true;
		}	
	
	
	if(movendo){
		update();
		movendo = false;
		}
	}
	
	public void setInimigoPontosVida(int pontosVida) {
		// TODO Auto-generated method stub
		
	}

	public void setInimigoDanoCausado(int danoCausado) {
		// TODO Auto-generated method stub
		
	}
	
	public int getDanoCausado() {
		return danoCausado;
	}
	
	public void setDanoCausado(int danoCausado) {
		this.danoCausado = danoCausado;
	}
	
	public int getPontosVida() {
		return pontosVida;
	}
	
	public void setPontosVida(int pontosVida) {
		this.pontosVida = pontosVida;
	}
	
}
```

## Comportamental

## 3. State

### 1.1 Contexto

<p align ="justify"> Permite a um objeto alterar seu comportamento quando o seu estado interno muda. O objeto parecerá ter mudado sua classe.

### 1.2 Código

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


## 4. Iterator

### 1.1 Contexto

<p align ="justify"> Permite descrever uma forma de percorrer os elementos de uma coleção sem violar o encapsulamento dessa coleção.

### 1.2 Código

```
protected GameObjectType playerCollision() {
	
		GameObjectType type = null;
		
		for(GameObject obj : sceneObjects) {
			
			if(playerInstance.collided(obj)) {
				
				if(obj.getType() == GameObjectType.WALL) {
					type = GameObjectType.WALL;
				} else if(obj.getType() == GameObjectType.QUESTION_ENNEMY) {
					type = GameObjectType.QUESTION_ENNEMY;
				} else if(obj.getType() == GameObjectType.REFERENCE_ITEM) {
					type = GameObjectType.REFERENCE_ITEM;
				} else if(obj.getType() == GameObjectType.SIMPLE_ENEMMY) {
					type = GameObjectType.SIMPLE_ENEMMY;
				} else if(obj.getType() == GameObjectType.OTHER) {
					type = GameObjectType.OTHER;
				} else if(obj.getType() == GameObjectType.NOTHING) {
					type = GameObjectType.NOTHING;
				} else if(obj.getType() == GameObjectType.TRANSITION) {
					type = GameObjectType.TRANSITION;
				}
				
			}
		
		}
		
		return type;
	}
```


## 5. Referências Bibliográficas
> Gamma, E., Helm, R., Johnson, R., Vlissides, J. Design Patterns: Elements of Reusable Object-Oriented Software. Addison Wesley, 2010.