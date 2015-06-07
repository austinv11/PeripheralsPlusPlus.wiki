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
  </tbody>
</table>

##Player Inventory Functions
