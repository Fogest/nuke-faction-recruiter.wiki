Welcome to the nuke-faction-recruiter wiki!


# Update Ally List

Simply run the script and log all of the faction ids in one big array.

Then put the faction whitelist array into the deduper to remove any whitelisted factions from the big list of allies.

Just don't navigate away from the Hall of Fame page and you can keep pushing to the same ids array. Make sure to remove the let ids = []; on subsequent calls though :)

```javascript
let ids = [];
for (let link of document.querySelectorAll("a[href^='factions.php']")) {
    ids.push(parseInt(link.href.split('ID=')[1]));
}
console.log(ids);



// dedup
let ids = [8336, 16628, 2736, 231, 11747, 16312, 230, 19, 9533, 9041, 11581, 3241, 18736, 8706, 6799, 89, 27370, 13665, 12094, 2013, 13784, 25874, 14365, 946, 8468, 13502, 8989, 7835, 7709, 8384, 20747, 8422, 27223, 14078, 16282, 33007, 8954, 22781, 8085, 9032, 18569, 10174, 27312, 8151, 366, 9100, 937, 6731, 9036, 33783, 11796, 8803, 8520, 9953, 9055, 8400, 33241, 9201, 8500, 30085, 11428, 14821, 6924, 8938, 22492, 8819, 7049, 35507, 7197, 26437, 2095, 8836, 8392, 7986, 14760, 36891, 21716, 10610, 15120, 15046, 10820, 355, 1149, 9412, 9176, 7282, 7227, 12893, 8766, 26043, 10856, 20465, 27266, 14686, 35776, 17133, 12863, 8867, 30820, 25025];

let factionWhiteList = [366, 8085, 8954, 9745, 12094, 12863, 13851, 17133, 21028];

let factionAllyList = ids.filter((el) => !factionWhiteList.includes(el));

console.log(factionAllyList);
```