This library allows automization of the fake users creation process, creating bots with fancy nicknames.

**[Download](https://github.com/domino54/title-packs/blob/master/Scripts/Libs/domino54/FakeUsers.Script.txt)**

### Functions

##### GetScriptVersion
* Returns `Text` containing actual script version (`"YYYY-MM-DD"`).

##### GetScriptName
* Returns `Text` containing actual script name (`"FakeUsers.Script.txt"`).

##### StartServer
* Updates fake users array on server restart.

##### UpdateAmount
* Changes amount of fake users. When amount is higher than previous number, new fake users are added. If amount is smaller than previous one, fake users are removed.
* Put this function inside `***Yield***` label, using script setting as the parameter.
* Parameters:
	* `Text _NbFakeUsers`: The target amount of the fake users.