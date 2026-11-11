## Things you will need
* [Blockbench](https://blockbench.net/downloads/)
* **Photo Editor** _(I use Photoshop CC, some good[FREE] alternatives are [GIMP](https://www.gimp.org/downloads/), [Paint.net](https://paint.net/download.html), and [ArtCraft](https://getartcraft.com/apps/))_
* MCPSkins Manager Plugin
* Pack Template
* [Skin Dev Modpack](https://drive.google.com/file/d/1iHQcVFikWjBc8ovZ1FXwYVAHo_sbiSvK/view?usp=sharing) (optional) [For Curseforge]

**Tip:** Install my mod TACZ Tools, this will allow you to closely inspect weapon skins in-game and control animation flow. Also Sodium & Iris for shaders/PBR. For shaders, IterationT/RP & Complementary seem to display PBR the best.


## Installing the Manager
1. Download MCPSkins Manager from here
2. Launch Blockbench, go to `File>Plugins>Load from File` and select `mcpskins_asset_manager.js` 
<img width="455" height="108" alt="Screenshot_6" src="https://github.com/user-attachments/assets/a335c9ab-496d-4c42-989b-4631d837de29" />

3. Scroll up on the home screen and you should see this
<img width="750" height="201" alt="Screenshot_7" src="https://github.com/user-attachments/assets/0f781843-7504-453f-92c8-7c37b5d4fbf0" />

## Installing the Modpack
1. In Curseforge, click 'Import' and select `Skins Dev Pack-v1.zip`
2. Right click on profile and choose `Open Folder`
3. Create a folder called `mcpskins` and extract the template in the folder. 
You should have a folder called `pack_name` inside the `mcpskins` folder
<img width="396" height="237" alt="Screenshot_8" src="https://github.com/user-attachments/assets/a61fdd2e-f01d-4d25-a1b2-6c3b603f3ba6" />

4. Launch the game and create a superflat world for testing (I use Water World preset)
5. Exit to main menu. You can leave the game running in the background if you're able to.

## Setting Up Your Skin Pack
1. Rename `mcpskins\pack_name` to a unique identifier for your pack. For this I will use `example` so my path is `mcpskins\example`
2. Open `mcpskins\pack_name\data` and rename the `pack_name` folder in here to your namespace. This is your packs MCPSkins identifier. I will use `examplepack`
<img width="349" height="166" alt="image" src="https://github.com/user-attachments/assets/a540c8ce-0a54-4bc7-8b34-0f0c20f3450b" />

3. Open Blockbench and click on `Open MCPSkins Manager` at the top of the home page.
4. Press `Select Pack` in the top right and point it to your `mcpskins` folder
<img width="755" height="259" alt="image" src="https://github.com/user-attachments/assets/6fc5be98-2d05-4805-9228-e4c8063dce65" />

Your screen should look like this. Make sure the file paths look correct.
<img width="1257" height="582" alt="image" src="https://github.com/user-attachments/assets/4836b51d-6255-467f-94fd-f4d46279468b" />

