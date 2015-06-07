The player interface allows interaction with a player's inventory. To interact with a player's inventory, a [permissions card](https://github.com/austinv11/PeripheralsPlusPlus/wiki/Permissions-Card) for that player must be placed inside the interface.

##Interface Functions
<table>
  <thead>
    <tr>
      <th>Function</th>
      <th>Returns</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>getPlayerInv(<em>string</em> playerName)</td>
      <td><em>playerInv</em> playerInventory | <em>boolean</em> success</td>
      <td>Returns a player inventory object linked to the passed player. If the interface does not have permission for that player, it will return false.</td>
    </tr>
    <tr>
      <td>setOutputSide(<em>string</em> direction)</td>
      <td><em>nil</em></td>
      <td>Sets the output side of the player interface to the passed direction. (north, south, east, west)</td>
    </tr>
    <tr>
      <td>setInputSide(<em>string</em> direction)</td>
      <td><em>nil</em></td>
      <td>Sets the input side of the player interface to the passed direction. (north, south, east, west)</td>
    </tr>
    <tr>
      <td>getOutputSide()</td>
      <td><em>string</em> outputSide</td>
      <td>Returns the output side of the player interface. (north, south, east, west)</td>
    </tr>
    <tr>
      <td>getInputSide()</td>
      <td><em>string</em> inputSide</td>
      <td>Returns the input side of the player interface. (north, south, east, west)</td>
    </tr>
  </tbody>
</table>

##Player Inventory Functions
<table>
  <thead>
    <tr>
      <th>Function</th>
      <th>Returns</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>getStackInSlot(<em>number</em> slotNum)</td>
      <td><em>table</em> itemstack</td>
      <td>Returns a table with information about the stack in the passed slot of the player's inventory.</td>
    </tr>
    <tr>
      <td>retrieveFromSlot(<em>number</em> slotNum, <em>number</em> amount)</td>
      <td><em>boolean</em> success</td>
      <td>Retrieves an itemstack from the player's inventory and puts it in the output side inventory.</td>
    </tr>
    <tr>
      <td>pushToSlot(<em>number</em> toSlot, <em>number</em> fromSlot, <em>number</em> amount)</td>
      <td><em>boolean</em> success</td>
      <td>Pushes an itemstack to the player's inventory to the specified slot from the input side inventory.</td>
    </tr>
    <tr>
      <td>push(<em>number</em> fromSlot, <em>number</em> amount)</td>
      <td><em>boolean</em> success</td>
      <td>Pushes an itemstack to the player's inventory from the input side inventory.</td>
    </tr>
  </tbody>
</table>