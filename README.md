Nashville Housing Data Cleaning Project (SQL)

This project focuses on cleaning and preparing the Nashville Housing dataset using SQL. The goal was to improve data consistency, handle missing values, standardize formats, remove duplicates, and restructure the dataset to make it ready for analysis and reporting.

✅ Steps Performed
1. Standardized the Date Format

The original SaleDate column contained data in different date formats.
To ensure consistency:
Converted the SaleDate column into the standard Date format.
Created a new column SaleDateConverted when direct update was not supported.

ALTER TABLE NashvilleHousing
Add PropertySplitAddress Nvarchar(255);

Update NashvilleHousing
SET PropertySplitAddress = SUBSTRING(PropertyAddress, 1, CHARINDEX(',', PropertyAddress) -1 );


2. Populated Missing Property Addresses

Some records had null PropertyAddress values.
Since properties with the same ParcelID refer to the same property, we populated missing addresses by self-joining the table.

Update a
SET PropertyAddress = ISNULL(a.PropertyAddress,b.PropertyAddress)
From NashvilleHousing a
JOIN NashvilleHousing b
	on a.ParcelID = b.ParcelID
	AND a.[UniqueID ] <> b.[UniqueID ]
Where a.PropertyAddress is null;

3. Split Address Fields into Separate Columns

The PropertyAddress and OwnerAddress fields contained combined values (e.g., “Street, City, State”).
For better readability and querying:

Split PropertyAddress into PropertySplitAddress & PropertySplitCity.
Split OwnerAddress into OwnerSplitAddress, OwnerSplitCity, and OwnerSplitState.
Used SUBSTRING, CHARINDEX, and PARSENAME functions.

ALTER TABLE NashvilleHousing
Add PropertySplitAddress Nvarchar(255);

Update NashvilleHousing
SET PropertySplitAddress = SUBSTRING(PropertyAddress, 1, CHARINDEX(',', PropertyAddress) -1 );

4. Normalized Categorical Values

The SoldAsVacant field contained Y and N.
Converted them to more descriptive terms Yes and No.

Update NashvilleHousing
SET SoldAsVacant = CASE 
                    When SoldAsVacant = 'Y' THEN 'Yes'
	                When SoldAsVacant = 'N' THEN 'No'
	                ELSE SoldAsVacant
	                END;

5. Removed Duplicate Records

Used a CTE (Common Table Expression) with ROW_NUMBER() to identify duplicate entries based on property-related fields, and removed rows where row number > 1.

WITH RowNumCTE AS (
    Select *,
	ROW_NUMBER() OVER (
	    PARTITION BY ParcelID, PropertyAddress, SalePrice, SaleDate, LegalReference
	    ORDER BY UniqueID
	) row_num
    From NashvilleHousing
)
SELECT *
From RowNumCTE
Where row_num > 1;

6. Dropped Unnecessary Columns

Removed unused columns that were no longer required after restructuring.

ALTER TABLE NashvilleHousing
DROP COLUMN OwnerAddress, TaxDistrict, PropertyAddress, SaleDate;

🎯 Outcome

The dataset is now consistent, structured, and analysis-ready.
All missing essential values were handled.
Redundant and duplicated records were removed.
Address fields were normalized for easier querying and reporting.

🛠️ Tools Used
Tool
SQL Server / SSMS     	Data cleaning and transformation
Window Functions       	Duplicate handling
String Functions	      Address field splitting
