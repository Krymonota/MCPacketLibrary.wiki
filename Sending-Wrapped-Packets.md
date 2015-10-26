## Sending Wrapped Packets
```java
package PACKAGE;

import org.bukkit.Bukkit;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.entity.PlayerDeathEvent;
import org.bukkit.scheduler.BukkitRunnable;

import com.craftapi.mcpacketlibrary.packet.MCPacketWrapper;

import PACKAGE.RespawnPacket;

public class PlayerDeathListener implements Listener {

    @EventHandler
    public void onPlayerDeath(PlayerDeathEvent event) {
        Player player = event.getEntity();

        new BukkitRunnable() {
            @Override
            public void run() {
                if (player != null)
                    MCPacketService.send(player, new RespawnPacket()); // Send the wrapped packet
            }
        }.runTaskLater(PLUGIN, 1L);
    }

}
```