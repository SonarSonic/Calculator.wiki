The Flux Controller is the controller block for Flux Plugs/Points. It requires a Flawless Diamond, six Reinforced Stone, and a Stable Stone to create, meaning you need at minimum a Flawless Calculator. It emits a light level of 15. The first sub-category of each of the four options below is the default mode for that option. The frequency for the Flux Controller must be greater than 0 for it to work, same as Flux Plugs/Points (See: [Frequency]()).

You can have a single Flux Controller for any amount of Flux Plugs/Points. You can have any amount of Flux Controllers for separate networks however, meaning you can have one network on Frequency 1045 using six Flux Plugs and 3 Flux Points and one Flux Controller. Then a another network on Frequency 1046 using 10 Flux Plugs and 20 Flux Points and one Flux Controller. The settings on the Controllers do not interfere with each other meaning that both of these networks can be set to charge items in your inventory (See Transmitter Options).

###Receive Options

Receive consists of five modes:

***Default***

If Default is selected, there is no specific order to energy sending. This means it will send energy to each point in order, respecting the max RF/t of both the Flux Plugs/Points. The order is initially the order each Plug/Point is chunk loaded, when they are not loaded they will not be recognized by the system. The Flux Plug/Points with a larger priority (as set in their own GUI), will appear earlier in the order, in descending order of priority.

***Even Distribution***

If Even Distribution is selected, the network will attempt to spread the power at a normal speed as evenly as possible across all Flux Plugs/Points. This disregards priority set in the individual GUI's and default order.

***Surge***

If Surge is selected, the network will transfer from every Flux Plug regardless of the max receive set on the Flux Points. Warning, this can cause a poor distribution as you could easily overflow your Flux Points. This speeds up the energy transfer rate by ignoring the Max Transfer set in individual Flux Plugs/Points.

***Hyper-Surge***

If Hyper-Surge is selected, the network will transfer at 4X the normal transfer rate. Warning, this can cause power loss in the network. Just like Surge, this ignores Max Transfer settings.

***God-Surge***

If God-Surge is selected, the network will transfer at 10X the normal transfer rate. Warning, this can cause power loss in the network. Just like Surge, this ignores Max Transfer settings.

***
###Send Options

Send consists of three modes:

***Default***

If Default is selected, there will be no preference on which Flux Plug to send from first.

***Largest First***

If Largest First is selected, the network will target the Flux Plug that can send the most RF/t and uses it before any other Flux Plug. This continues down the line until you reach the Flux Plug that sends the least RF/t.

***Smallest First***

If Smallest First is selected, the network will target the Flux Plug that can send the least RF/t and uses it before any other Flux Plug. This continues down the line until you reach the Flux Plug that sends the most RF/t.

***
###Transmitter Options

Transmitter consists of two modes:

***False***

If False is selected, item's in the owner of the Controller's inventory, and those who have added their Locators, will not have their items charged.

***True***

If True is selected, item's in the owner of the Controller's inventory, and those who have added their Locators, will have their items passively charged. This means all items that take a RF or EU (for IC2) charge. This effect only happens while in the same dimension as the Flux Controller. Items are charged using the Flux Plugs connected to the frequency of the Controller. Flux Plugs are selected according to previous options set (Send and Receive Modes).

***
###Protection Options

Protection consists of two modes:

***Public***

If Off is selected, anyone may access the GUI's of the Flux Plugs/Points/Controller meaning anyone could potentially figure out your frequencies, or change them to their own. If someone knows your frequency, they could even protect your Flux Plug/Points using their own Controller! It is always recommended to have Protection on at all times on multiplayer servers.

***Private***

If On is selected, only the owner of the Flux Plugs/Points/Controller, and those who have added their Locators, may access their respective GUI's. Thus enabling protection from any thief attempting to steal your power for themselves.

***

###Gallery

***Flux Controller***

![](http://i.imgur.com/1uFSYJ2.png)

***Flux Controller GUI***

![]()

***Flux Controller Recipe***

![](http://i.imgur.com/efOzLmz.png)
