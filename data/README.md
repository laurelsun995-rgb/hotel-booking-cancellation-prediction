# Data

This project uses the **Hotel Booking Demand** dataset.

- Source: [Hotel Booking Demand Dataset (Kaggle)](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- Original paper: Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief*, 22, 41-49.

## How to reproduce

1. Download `hotel_bookings.csv` from the Kaggle link above.
2. Place it in this `data/` folder.
3. Run `notebooks/01_data_cleaning.ipynb` first — it will produce `hotel_bookings_cleaned.csv` in this folder.
4. Then run `notebooks/02_modeling.ipynb`, which loads the cleaned file.

Raw and cleaned CSV files are not tracked in this repository (see `.gitignore`) due to file size.
