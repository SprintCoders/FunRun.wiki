```javascript
User = {
	_id: { type: String, required: true, unique: true },
	first_name: { type: String, required: true },
	last_name: { type: String, required: true },
	gender: { type: Number, required: true },
	dob: {
		year: Number,
		mongth: Number,
		day: Number
	},
	email: { type: String, required: true },
	profile_img_url: String,
	slogan: String,
	weight: Number
}

Activity = {
	_id: { type: String, required: true, unique: true },
	user_id: { type: String, required: true },
	ongoing: Boolean,
	current_distance: Number,
	current_duration: Number,
	start_time: { type: Date, required: true },
	start_location: {
		x: String,
		y: String,
		city: String,
		state: String,
		zip: Number
	},
	tracking: [
		{
			time: Date,
			x: String,
			y: String
		}
	],
	end_location: {
		x: String,
		y: String,
		city: String,
		state: String,
		zip: Number
	},
	rating: Number,
	poster_id: { type: String, required: false },
	summary_image_url: String
}

Poster = {
	_id: { type: String, required: true, unique: true },
	user_id: { type: String, required: true },
	activity_id: { type: String, required: true },
	text: String,
	photo_links: [ String ],
	post_time: { type: Date, required: true }
}

Log = {
	_id: { type: String, required: true, unique: true },
	user_id: { type: String, required: true, unique: true },
	days: [
		{
			activity_time: Date,
			activity_city: {
				city: String,
				state: String,
				zip: Number
			},
			activity_distance: Number,
			activity_duration: Number,
			rating: Number
		}
	],
	heatmap_img_url: String
}
```