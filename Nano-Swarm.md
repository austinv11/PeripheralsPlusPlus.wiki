A Nano Swarm is a throwable entity that will infect the first mob it touches. After infecting the mob, a player can control what the infected mob does by communicating with the nano swarm through an [antenna](https://github.com/austinv11/PeripheralsPlusPlus/wiki/Antenna). Before a nano swarm can be thrown, it first must be linked to an antenna. To do this, simply right click on an antenna with the swarm in your hand.

Many attribues of the infected entity can be accessed through the nano swarm. 
##Attributes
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
				<td>isPlayer()</td>
				<td><em>boolean</em> isPlayer</td>
				<td>Returns whether or not the entity is a player.</td>
			</tr>
			<tr>
				<td>getHealth()</td>
				<td><em>number</em> health</td>
				<td>Returns the entity's current health.</td>
			</tr>
			<tr>
				<td>getMaxHealth()</td>
				<td><em>number</em> maxHealth</td>
				<td>Returns the entity's maximum health.</td>
			</tr>
			<tr>
				<td>isDead()</td>
				<td><em>boolean</em> isDead</td>
				<td>Returns whether or not the entity is dead.</td>
			</tr>
			<tr>
				<td>getRemainingBots()</td>
				<td><em>number</em> remainingBots</td>
				<td>Returns the number of nanobots left in the entity.</td>
			</tr>
			<tr>
				<td>getDisplayName()</td>
				<td><em>string</em> name</td>
				<td>Returns the entity's display name.</td>
			</tr>
		</tbody>
	</table>