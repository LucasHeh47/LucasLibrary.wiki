### Create a Game Class
when creating your main Game class, extend the GameLib class, add a constructor, and implement necessary functions
```
public class Game extends GameLib {

	public Game(String gameTitle, Vector2D res, int targetFPS) {
		super(gameTitle, res, targetFPS);
		// TODO Auto-generated constructor stub
	}

	@Override
	public void update(double deltaTime) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void render(Graphics2D g) {
		// TODO Auto-generated method stub
		
	}

}
```

### Display game window
Create a Main class and within your main method create a Game instance and call its start method.

```
public class Main {
	
	public static void main(String[] args) {
		String gameName = "Tutorial Game";
		Vector2D screenResolution = new Vector2D(1920, 1080);
		int maxFramesPerSecond = 260;
		
		Game game = new Game(gameName, screenResolution, maxFramesPerSecond);
		
		game.start();
	}

}
```

