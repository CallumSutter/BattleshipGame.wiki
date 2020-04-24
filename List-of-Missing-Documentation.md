### GameController.vb
* `PlayHitSequence(ByVal row As Integer, ByVal column As Integer, ByVal showAnimation As Boolean)`
* `PlayMissSequence(ByVal row As Integer, ByVal column As Integer, ByVal showAnimation As Boolean)`
### GameResource.vb
* `LoadFonts()`
* `LoadImages()`
* `LoadSounds()`
* `ShowLoadingScreen()`
* `PlaySwinGameIntro()`
* `ShowMessage(ByVal message As String, ByVal number As Integer)`
* `EndLoadingScreen(ByVal width As Integer, ByVal height As Integer)`
* `NewFont(ByVal fontName As String, ByVal filename As String, ByVal size As Integer)`
* `NewImage(ByVal imageName As String, ByVal filename As String)`
* `NewTransparentColorImage(ByVal imageName As String, ByVal fileName As String, ByVal transColor As Color)`
* `NewTransparentColourImage(ByVal imageName As String, ByVal fileName As String, ByVal transColor As Color)`
* `NewSound(ByVal soundName As String, ByVal filename As String)`
* `NewMusic(ByVal musicName As String, ByVal filename As String)`
* `FreeFonts()`
* `FreeImages()`
* `FreeSounds()`
* `FreeMusic()`
* `FreeResources()`
### GameLogic.vb
* `SwinGame.PlayMusic(GameMusic("Background"))`
* `SwinGame.StopMusic()`
### UtilityFunction.vb
* `AddExplosion(ByVal row As Integer, ByVal col As Integer)`
* `AddSplash(ByVal row As Integer, ByVal col As Integer)`
* `AddAnimation(ByVal row As Integer, ByVal col As Integer, ByVal image As String)`
* `UpdateAnimations()`
* `DrawAnimations()`
* `DrawAnimationSequence()`
### Player.vb
* `RandomizeDeployment()`
* `ReadOnly Property Score()`
* `ReadOnly Property Hits()`
* `ReadOnly Property IsDestroyed()`
### Ship.vb
* `ReadOnly Property Column()`
* `ReadOnly Property Direction()`
* `ReadOnly Property IsDestroyed()`

