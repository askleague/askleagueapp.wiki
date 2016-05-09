Summoner requests are the most complicated of them all due to the massive amount of data that is associated with your summoner account. Summoner requests are different in the sense that a summoner name could be longer than one or two words and can be just about anything. Because of this, we implemented a delimiter using '?'. Anything after the '?' delimiter can be in any order so long as "Summoner [summonername]" go before it.

There are also distinct differences between ranked and unranked. Some stats may not be applicable to both types of requests.

### Basic tweet structure and examples
@Askleague Summoner [Summonername] ? [value] [champion] [unranked] [season] [mode]

@Askleague Summoner Test Summoner ? Wins Unranked 2016 Aram

@Askleague Summoner Test Summoner ? Minions Killed 2014 Unranked 5v5

@Askleague Summoner Test Summoner ? Gold Twisted Fate Ranked 2015

@Askleague Summoner Test Summoner ? Penta Kills Riven Ranked

@Askleague Summoner Test Summoner ? Deaths Ranked 2013

#### Primary valid terms and their meanings
Ranked: Pulls data from ranked info. If no champion is specified, cumulative data from all champions is returned

Unranked: Pulls data from unranked info. If no mode is specified, data from normal 5v5 is returned

2013: Pulls data from Season 3

2014: Pulls data from the 2014 Season

2015: Pulls data from the 2015 Season

2016: Pulls data from the 2016 Season

Champion: Any currently playable champion can be placed in here. This only applies to Ranked data.

### Valid value terms and their meanings
Triple Kills: Total number of triple kills

Damage Taken: Total damage taken

Physical Damage: Total physical damage dealt

Magic Damage: Total magic damage dealt

Total Damage: Total damage dealt

Healed: Total amount of health healed

Deaths: Total number of deaths

Games played: Total number of sessions played

Assists: Total number of assists

Turret Kills: Total number of turret kills

Minion Kills: Total minion kills

Jungle Minion Kills: Total number of jungle minions killed

Losses: Total number of sessions lost

Wins: Total number of sessions won

Gold: Total gold earned

Champion Kills: Total number of champions killed

Max Champions killed: Maximum number of champion kills in one session

Critical Strike: Largest critical strike made

Ranked Premade: Number of premade ranked games played

Killing Spree: Largest killing spree

Double Kills: Number of Double kills achieved

Quadra Kills: Number of Qudra kills achieved

Penta Kills: Number of Penta kills achieved

Hexa Kills: NUmber of Hexa kills achieved

Time Living: Amount of time spent alive

Longest Game: Longest time spent in a game

Most Kills: Most champion kills per session

Bot Games: Total bot games played

First Bloods: Number of first bloods

Ranked Solo: Number of ranked solo games played

Normal Games: Number of normal games played

Spells: Number of spells cast

Most Deaths: Max number of deaths

### Valid mode terms and their meanings

Unranked 5v5: Summoner's Rift unranked games

Unranked 3v3: Twisted Treeline unranked games

Dominion: Dominion/Crystal Scar games

Aram: ARAM/Howling Abyss games

Coop 5v5: Summoner's Rift and Crystal Scar games played against AI

Coop 3v3: Twisted Treeline games played against AI

Ranked 5v5: Summoner's Rift ranked solo queue games

Ranked Team 3v3: Twisted Treeline ranked team games

Ranked Team 5x5: Summoner's Rift ranked team games

One For All: One for All games

Snowdown 1v1: Snowdown Showdown 1x1 games

Snowdown 2v2: Snowdown Showdown 2x2 games

Hexakill: Summoner's Rift 6x6 Hexakill games

Hexakill 3v3: Howling Abyss 6v6 Hexakill games

Team Builder: Team Builder games

URF: Ultra Rapid Fire games

URF Bots: Ultra Rapid Fire games played against AI

Nightmare: Summoner's Rift games played against Nightmare AI

Ascension: Ascension games

Poro King: King Poro games

Counter: Nemesis games

Bilgewater: Black Market Brawlers games
