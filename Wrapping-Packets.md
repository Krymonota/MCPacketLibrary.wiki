## Wrapping Packets
```java
package PACKAGE;

import java.util.Arrays;
import java.util.List;

import net.minecraft.server.PACKAGE_VERSION.Packet;
import net.minecraft.server.PACKAGE_VERSION.PacketPlayInClientCommand;
import net.minecraft.server.PACKAGE_VERSION.PacketPlayInClientCommand.EnumClientCommand;

import com.craftapi.mcpacketlibrary.packet.IMCPacket;

public class RespawnPacket implements IMCPacket {

    @Override
    public Packet<?> getPacket() {
        PacketPlayInClientCommand packet = new PacketPlayInClientCommand(EnumClientCommand.PERFORM_RESPAWN);

        return packet;
    }

    @Override
    public List<Integer> getProtocol() {
        return Arrays.asList(47);
    }

}
```