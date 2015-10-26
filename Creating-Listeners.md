## Creating listeners
```java
package PACKAGE;

import net.minecraft.server.PACKAGE_VERSION.Packet;

import org.bukkit.entity.Player;

import com.craftapi.mcpacketlibrary.interceptor.MCPacketListener;
import com.craftapi.mcpacketlibrary.interceptor.event.MCPacketReceiveEvent;
import com.craftapi.mcpacketlibrary.interceptor.event.MCPacketSendEvent;

public class PacketListener implements MCPacketListener {

    @Override
    public void onPacketReceive(MCPacketReceiveEvent event) {
        Player player = event.getPlayer();
        Packet packet = event.getPacket();
        // Do something with the packet

        // Example:
        if (packet instanceof PacketPlayInClientCommand) {
            EnumClientCommand command = (EnumClientCommand) ReflectionUtil.get("a", packet);

            switch(command) {
                case OPEN_INVENTORY_ACHIEVEMENT:
                    event.setCancelled(true);
                    break;
                case PERFORM_RESPAWN:
                    break;
                case REQUEST_STATS:
	            break;
            }
        }
    }

    @Override
    public void onPacketSend(MCPacketSendEvent event) {
        Player player = event.getPlayer();
        Packet packet = event.getPacket();
        // Do something with the packet
    }

}
```