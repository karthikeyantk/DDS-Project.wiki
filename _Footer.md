import os
import glob

path = 'C:/Users/c_ThangaveluK/Desktop/csv docs'

extension = '.csv'

for root,dirs_list,files_list in os.walk(path):
    for file_name in files_list:
        if os.path.splitext(file_name)[-1] == extension:
            file_name_path = os.path.join(root,file_name)
            print (file_name)
            print (file_name_path)


def get_latest_file():
    
    filename = max(glob.glob(path),key=os.path.getmtime)
    return filename

print(get_latest_file())