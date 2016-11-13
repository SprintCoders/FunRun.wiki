```javascript
UserProfile = { // assume UserProfile extends PFUser
	_id: { type: String, required: true, unique: true },
	PFUser_name: { type: String, required: true, unique: true },
	first_name: { type: String, required: true },
	last_name: { type: String, required: true },
	gender: { type: Number, required: false },
	dob: {
		year: Number,
		mongth: Number,
		day: Number
	},
	profile_img_url: String,
	slogan: String,
	weight: Number
}

Activity = {
	_id: { type: String, required: true, unique: true },
	user_id: { type: String, required: true },
	status: enum {RUNNING, PAUSE, FINISHED}
	distance: Number,
	duration: Number,	
	trk: [
		{
			time: Date,
			lon: Double,
			lat: Double,
			ele: Double
		}
	],
	rating: Number,
	comment: String
	//summary_image_url: String
}

Goal = {
	_id: { type: String, required: true, unique: true },
	UserProfile_id: { type: String, required: true},
	goal_type: { type: String, enum ["RACE", "LOSE_WEIGHT", "EXERCISE"]},
	race_type: {
		"half_marathon": 12,
		"full_marathon": 24,
		"5k": 3,
		"not_race": 0
	}
	target_type: { type: String, enum ["distance", "duration", "weight_lose", "activity_number"] },
	target: Number,
	start_date: Date,
	end_date: Date,
	completion: Boolean 
}

Schedule = {
	_id: { type: String, required: true, unique: true },
	setup_time: Date,
	target_time: Date,
	target_distance: Number,
	target_duration: Number,
	repeating: { type: String, enum ["Every_n_day", "Every_week"]}
}

```
