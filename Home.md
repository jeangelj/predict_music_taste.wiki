##Available Features

from hdf5 10,000 subset:
song_id = 
song_title = 
song_duration = 
song_release_year = 
song_hot = 
song_speed = 
song_energy = 
artist_name = 
song_dance = 
song_bar = 
song_beat = 
song_time_signature = 
song_tat = 
song_mode = 
song_key = 
artist_familar = 
artist_hot = 

##Visualization

##Process

### 1.get data

#### read in different data sets

##### hdf5 song details 
(see Getting the Million Song Dataset (HDF5).ipynb)

Used https://github.com/tbertinmahieux/MSongsDB/blob/master/PythonSrc/hdf5_getters.py 


genre data

##### kaggle files


##### lyrics data

I currently managed to get all of the lyrics data as a sqlite database in AWS EC2 python. 
https://github.com/tbertinmahieux/MSongsDB/blob/master/Tasks_Demos/Lyrics/mxm_dataset_to_db.py

However, I haven't managed to get it into a format where I can merge it with the rest of the data. 

#####genre data
   
#### merge different data sets

### 2. clean data

### 3. visualize and analyze data

### 4. get data ready for model

#### add additional features 

#### use k-means clustering to add additional features

####split into 3 portions
Split data into train, cross-validation and test sets. (what percentages?)

### 5. decide on model

### 6. test model 
