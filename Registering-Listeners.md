## Registering Listeners
```java
package PACKAGE;

import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

import com.craftapi.mcpacketlibrary.MCPacketLibrary;

import PACKAGE.PacketListener;

public class PacketPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        MCPacketLibrary.getPacketManager().registerListener(new PacketListener());
    }

}
```