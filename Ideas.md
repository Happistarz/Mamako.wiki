Transparent loader

ProjectSettings -> Advanced Settings -> Per Pixel Transparency

GetViewPort().TransparentBg = true/false;

---

Capture button:

Macro -> "capture" -> Input.IsActionJustPressed("capture");

// ImageTexture.CreateFromImage(GetViewPort().GetTexture().GetImage());

```gdscript
func _ready():
	await RenderingServer.frame_post_draw
	$Viewport.get_texture().get_image().save_png("user://Screenshot.png")
```

---

https://docs.godotengine.org/en/stable/classes/class_displayserver.html#class-displayserver-method-window-request-attention

https://docs.godotengine.org/en/stable/classes/class_displayserver.html#class-displayserver-method-clipboard-get

https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.3.html#id4

---
https://www.youtube.com/watch?v=yWIH7hHfWyU
https://www.youtube.com/watch?app=desktop&v=jWDrNAbps7Q
https://www.youtube.com/watch?v=WvKWqx98Z10