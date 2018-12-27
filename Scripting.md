Example script that will create a new pattern in the first default instrument track,
then generate random notes, and continuously randomize the note values.

save below into myscript.js and run it with: `lmms --script myscript.js`
 
```javascript
setInterval( 
	function(){ 
		if (! lmms.song.getInstrumentTrack(0).numOfTCOs()) {
			lmms.song.getInstrumentTrack(0).newPattern();
		}
		var pat = lmms.song.getInstrumentTrack(0).getPattern(0);
		if (! pat.getNumNotes()) {
			for (var i=0; i<50; i++) {
				pat.newNote(i*10, 50*random() );
			}
		}
		for (var i=0; i<pat.getNumNotes(); i++) {
			var note = pat.getNote(i);
			if (random() > 0.5) {
				note.setKey( (8*random())+64 );
			}
		}
	},
	30
);
```

download the scripting-fork from the master branch at:
https://github.com/hartsantler/lmms/tree/master 