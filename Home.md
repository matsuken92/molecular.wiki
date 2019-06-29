```sh
mkdir -p ~/work/molecular/input
cd ~/work/molecular/input
kaggle competitions download -c champs-scalar-coupling

unzip train.csv.zip
unzip test.csv.zip
unzip structures.csv.zip
unzip sample_submission.csv.zip

sudo chmod 777 train.csv
sudo chmod 777 test.csv
sudo chmod 777 structures.csv
sudo chmod 777 sample_submission.csv
```


```sh
kaggle competitions submit -c champs-scalar-coupling -f submission.csv -m "Message"
```


```sh
cd ~/work
scp -i ~/key/google_compute_engine -r 10.138.0.13:/home/kenichi.matsui/work/molecular/ ./
# scp -i ~/key/google_compute_engine -r 10.138.0.13:/home/kenichi.matsui/work/molecular/processed/v001/ ./
```


```sh


scp -i ~/key/google_compute_engine -r 10.138.0.18:/home/kenichi.matsui/work/molecular/processed/v003/*.* ./
scp -i ~/key/google_compute_engine -r 10.138.0.18:/home/kenichi.matsui/work/molecular/processed/v003/v003_033/*.* ./

scp -i ~/key/google_compute_engine -r 10.138.0.18:/home/kenichi.matsui/work/molecular/input/sample_submission.csv ./
scp -i ~/key/google_compute_engine -r 10.138.0.18:/home/kenichi.matsui/work/molecular/input/train.csv ./
scp -i ~/key/google_compute_engine -r 10.138.0.18:/home/kenichi.matsui/work/molecular/input/test.csv ./
scp -i ~/key/google_compute_engine -r 10.138.0.18:/home/kenichi.matsui/work/molecular/input/structures.csv ./
scp -i ~/key/google_compute_engine -r 10.138.0.18:/home/kenichi.matsui/work/molecular/input/scalar_coupling_contributions.csv ./
```