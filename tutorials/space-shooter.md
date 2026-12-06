# Space Shooter – Verteidige die Galaxie!

### @explicitHints true

## Willkommen im Weltall! @showdialog

In diesem Tutorial entwickelst du Schritt für Schritt dein eigenes Space-Shooter-Spiel. Du steuerst ein Raumschiff, weichst Asteroiden aus und schießt sie ab. Für Treffer bekommst du Punkte. Wenn du zu oft getroffen wirst, ist das Spiel vorbei.

Wir bauen das Spiel gemeinsam auf. Teste es nach jedem größeren Schritt im Simulator.

## 1. Gestalte den Weltraum

Zuerst braucht unser Spiel eine passende Umgebung.

- :tree: Öffne `||scene:Scene||`.
- :tree: Füge `||scene:set background color to||` in `||loops:on start||` ein.
- :mouse pointer: Wähle eine dunkle Farbe.

#### ~ tutorialhint

```blocks
scene.setBackgroundColor(15)
```

## 2. Erstelle dein Raumschiff

Jetzt brauchen wir eine Spielfigur.

- :tree: Öffne `||sprites:Sprites||`.
- :tree: Erstelle mit `||variables(sprites):set mySprite to sprite||` einen neuen Sprite.
- :paint brush: Wähle im Bildeditor ein Raumschiff oder zeichne dein eigenes.
- :mouse pointer: Gib dem Sprite den Typ **Player** und benenne die Variable `ship`.

#### ~ tutorialhint

```blocks
let ship = sprites.create(img`
    . . . . . 8 . . . . .
    . . . . 8 8 8 . . . .
    . . . 8 8 8 8 8 . . .
    . . 8 8 8 8 8 8 8 . .
    . 8 8 8 8 8 8 8 8 8 .
    . . . . 8 8 8 . . . .
    . . . 8 8 . 8 8 . . .
`, SpriteKind.Player)
```

## 3. Bewege das Raumschiff

Ein Spiel wird interaktiv, wenn du deine Figur steuern kannst.

- :tree: Öffne `||controller:Controller||`.
- :tree: Füge `||controller:move mySprite with buttons||` in `||loops:on start||` ein.
- :mouse pointer: Wähle `ship` als Sprite.
- :binoculars: Teste die Pfeiltasten im Simulator.

#### ~ tutorialhint

```blocks
controller.moveSprite(ship, 100, 100)
```

## 4. Halte dein Raumschiff im Spielfeld

Dein Raumschiff soll nicht aus dem Bildschirm verschwinden.

- :tree: Suche in `||sprites:Sprites||` den Block, der einen Sprite im Bildschirm hält.
- :tree: Wende ihn auf `ship` an.
- :binoculars: Teste die Bewegung bis an alle Bildschirmränder.

#### ~ tutorialhint

```blocks
ship.setStayInScreen(true)
```

## 5. Erstelle einen Asteroiden

Jetzt bekommt dein Spiel Hindernisse. Wir erstellen einen Asteroiden, der von oben nach unten fliegt.

- :tree: Erstelle einen Sprite mit einem Asteroiden-Bild.
- :mouse pointer: Gib ihm den Typ **Enemy**.
- :tree: Setze seine Position oben im Spielfeld.
- :tree: Gib ihm eine Geschwindigkeit nach unten.

Erstelle ihn zunächst einmal in `||loops:on start||`. Im nächsten Schritt sorgen wir für Nachschub.

#### ~ tutorialhint

```blocks
let asteroid = sprites.create(img`
    . . . 7 7 7 . . .
    . . 7 8 8 8 7 . .
    . 7 8 8 7 8 8 7 .
    7 8 7 8 8 8 7 8 7
    7 8 8 8 7 8 8 8 7
    . 7 8 7 8 8 7 7 .
    . . 7 7 7 7 7 . .
`, SpriteKind.Enemy)
asteroid.setPosition(80, 0)
asteroid.setVelocity(0, 50)
```

## 6. Lass regelmäßig neue Asteroiden erscheinen

Ein einzelner Asteroid wäre einfach. Wir wollen, dass immer wieder neue Hindernisse auftauchen.

- :tree: Öffne `||game:Game||` und suche `||game:on game update every||`.
- :mouse pointer: Stelle das Intervall auf ungefähr **1000 ms**.
- :tree: Erstelle innerhalb dieses Ereignisses einen Asteroiden.
- :tree: Verwende `||math:pick random||`, damit er an einer zufälligen X-Position erscheint.
- :tree: Gib ihm eine Geschwindigkeit nach unten.

1000 ms bedeutet: ungefähr jede Sekunde erscheint ein neuer Asteroid.

#### ~ tutorialhint

```blocks
game.onUpdateInterval(1000, function () {
    let asteroid = sprites.create(img`
        . . . 7 7 7 . . .
        . . 7 8 8 8 7 . .
        . 7 8 8 7 8 8 7 .
        7 8 7 8 8 8 7 8 7
        7 8 8 8 7 8 8 8 7
        . 7 8 7 8 8 7 7 .
        . . 7 7 7 7 7 . .
    `, SpriteKind.Enemy)
    asteroid.setPosition(randint(10, 150), 0)
    asteroid.setVelocity(0, 50)
})
```

## 7. Schieße auf die Asteroiden

Jetzt wird aus dem Ausweichspiel ein Space Shooter!

- :tree: Öffne `||controller:Controller||`.
- :tree: Verwende `||controller:on A button pressed||`.
- :tree: Erstelle darin ein Projektil, das vom Raumschiff nach oben fliegt.
- :mouse pointer: Verwende `ship` als Ausgangspunkt und eine negative Y-Geschwindigkeit.

Tipp: Der Block heißt `||sprites:projectile from sprite||`.

#### ~ tutorialhint

```blocks
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    sprites.createProjectileFromSprite(img`
        . 2 .
        2 2 2
        . 2 .
    `, ship, 0, -100)
})
```

## 8. Erkenne Treffer und sammle Punkte

Wenn ein Schuss einen Asteroiden trifft, soll dieser verschwinden und du bekommst einen Punkt.

- :tree: Öffne `||sprites:Sprites||` und füge ein Overlap-Ereignis ein.
- :mouse pointer: Wähle **Projectile** und **Enemy** als Sprite-Typen.
- :tree: Zerstöre beide Sprites nach der Kollision.
- :tree: Erhöhe in `||info:Info||` den Punktestand um 1.

Ein Overlap-Ereignis wird ausgeführt, wenn sich zwei Sprites berühren oder überlappen.

#### ~ tutorialhint

```blocks
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (projectile, asteroid) {
    projectile.destroy()
    asteroid.destroy(effects.disintegrate, 100)
    info.changeScoreBy(1)
})
```

## 9. Gib dem Spiel Leben

Asteroiden sind auch gefährlich. Wenn einer dein Raumschiff trifft, verlierst du ein Leben.

- :tree: Setze in `||loops:on start||` die Leben auf **3**.
- :tree: Erstelle ein Overlap-Ereignis für **Player** und **Enemy**.
- :tree: Verringere darin die Leben um 1.
- :tree: Zerstöre den Asteroiden nach dem Treffer.

#### ~ tutorialhint

```blocks
info.setLife(3)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (player, asteroid) {
    asteroid.destroy(effects.disintegrate, 100)
    info.changeLifeBy(-1)
})
```

## 10. Lege fest, wann das Spiel endet

Jetzt braucht dein Spiel klare Regeln.

- :tree: Öffne `||info:Info||` und verwende das Ereignis für **0 Leben**.
- :tree: Beende das Spiel dort mit **Game Over**.
- :tree: Ergänze eine Gewinnbedingung: Bei **10 Punkten** hast du gewonnen.

#### ~ tutorialhint

```blocks
info.onLifeZero(function () {
    game.over(false)
})

game.onUpdate(function () {
    if (info.score() >= 10) {
        game.over(true)
    }
})
```

## 11. Teste und verbessere dein Spiel

Spiele mehrere Runden. Ist das Spiel zu leicht oder zu schwer?

Du kannst:
- das Asteroiden-Intervall verkürzen,
- die Asteroiden schneller machen,
- die Startleben verändern,
- die Zielpunktzahl erhöhen.

Teste Änderungen einzeln, damit du ihre Wirkung erkennst.

## 12. Bonus: Mach dein Spiel einzigartig

Wenn die Grundversion funktioniert, kannst du eigene Ideen einbauen:

- Gestalte eigene Raumschiff- und Asteroiden-Bilder.
- Füge Sound beim Schießen oder bei einem Treffer hinzu.
- Erstelle einen besonders schnellen oder großen Asteroiden.
- Lass die Schwierigkeit mit dem Punktestand steigen.
- Baue einen Endgegner ein.

## Geschafft! @showdialog

Du hast einen eigenen Space Shooter gebaut und zentrale Bausteine der Spieleentwicklung verwendet: Sprites, Steuerung, Ereignisse, Kollisionen, Zufallswerte, Punkte, Leben und Bedingungen.

Jetzt kannst du die Grundidee verändern oder ein völlig anderes Spiel entwickeln!
