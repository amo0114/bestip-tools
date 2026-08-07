

# bestip-tools

`bestip-tools` is a tool for processing and updating IP test results, automatically optimizing and selecting IPs in conjunction with [Text File Storage CF-Workers-TEXT2KV](https://github.com/cmliu/CF-Workers-TEXT2KV) and [CF-Torjan](https://github.com/cmliu/epeius). This toolkit includes two main scripts:

## Disclaimer

- This disclaimer applies to the "bestip-tools" project on GitHub (hereinafter referred to as "the Project"), available at: [https://github.com/amo0114/bestip-tools](https://github.com/amo0114/bestip-tools)
- This project is open source, and the provided code and documentation are for learning and reference purposes only. We are not responsible for any direct or indirect losses caused by the use of this project. Please use this project in compliance with relevant laws and regulations. By using this project, you agree to the following disclaimer
### Purpose
The project is designed and developed solely for learning, research, and security testing purposes. It aims to provide security researchers, academics, and tech enthusiasts with a toolkit for processing IP test data.

### Legality
Users must comply with local laws and regulations when downloading and using this project. Users are responsible for ensuring that their usage complies with the laws, regulations, and other applicable rules of their respective regions.

### Liability
As the author of this project (hereinafter referred to as "the Author"), I emphasize that this project should only be used for legal, ethical, and educational purposes. The Author does not encourage, support, or promote any form of illegal use of this project. If the project is found to be used for illegal or unethical activities, the Author will strongly condemn such behavior.

The Author bears no responsibility for any illegal activities conducted by any individual or group using this project. Users bear full responsibility for any consequences arising from their use of this project. The Author is not liable for any direct or indirect damages that may result from the use of this project.

By using this project, users acknowledge and agree to all terms of this disclaimer. If you do not agree with these terms, you should immediately stop using the project. The Author reserves the right to update this disclaimer at any time without prior notice. The latest version of this disclaimer will be published on the project's GitHub page.


## Script Overview

### `update.sh`

The `update.sh` script is used to process generated result files. It reads the result files and performs update operations as needed (uploading to the text file storage `CF-Workers-TEXT2KV`). Ensure the script has executable permissions and adjust it as necessary. <b>This script must be placed in the result folder, which is generated after running `automate_iptest.sh`.</b>

### `automate_iptest.sh`

The `automate_iptest.sh` script is used for automatic IP optimization and selection. It reads the airport code file (`iata-codes.txt`), performs tests, and outputs result files. This script also sends test results to Telegram. <b>Before execution, please manually configure the registration code inside bestip.</b>

## Usage Instructions

1. **Install Dependencies**

   Before running the scripts, ensure all necessary dependencies are installed. If using the `automate_iptest.sh` script, you need to install `sshpass` and `curl`. You can install them using the following command:

   ```bash
   sudo apt-get install sshpass curl
   ```
2. **Set Permissions**
    ```bash
    chmod -R 755 directoryname # folder name
    ```
3. **Edit iata_codes.txt (Airport Codes)**
   >**Format is as follows, one per line. For detailed workflow, see automate_iptest.sh**
   ```bash
   HKG
   NRT
   TPE
   IAD
   KIX
   ICN
   LED  # Due to a logic issue in automate_iptest.sh, the last airport code will not be executed by default!!!!
   ```   
4. **Add a Cron Scheduled Task on VPS**
   ```bash
   crontab -e # Enter crontab editor (default is vim)
     # Press 'i' to enter insert mode
    0 0 * * * /home/user/scripts/example_script.sh >> /var/log/example_script.log 2>&1
     # Instructions:
     # Execution time: The task will run at 00:00 (midnight) daily.
     # Script path: /home/user/scripts/example_script.sh
     # Log file: Standard output and standard error will be appended to /var/log/example_script.log.
     # After input, press ESC, type :wq, and press Enter to save.

   ```     
5. **Log File Push**
   After the script finishes execution, a `script.log` file will be generated and pushed to your configured `Telegram Bot`.   
    

## Contributing

Suggestions for improvements or code contributions are welcome! We encourage community participation to enhance this project. You can contribute in the following ways:

- **Create a Pull Request**: If you have feature improvements or bug fixes, please fork this project, commit your changes, and contribute via a Pull Request.
- **Submit Issues**: If you encounter a bug or have feature suggestions, please submit an Issue on GitHub to help us track and address it.

Please ensure your changes are tested before submitting a Pull Request, and provide detailed descriptions upon submission.

## License

This project is licensed under the [MIT License](LICENSE). For detailed information, please refer to the LICENSE file.

## Star it!

[![Stargazers over time](https://starchart.cc/amo0114/bestip-tools.svg?variant=adaptive)](https://starchart.cc/amo0114/bestip-tools)

## Acknowledgements

- Thanks to [CMLiussss](https://github.com/cmliu) and contributors of [epeius](https://github.com/cmliu/epeius) for providing valuable code and guidance.
- Special thanks to [cmliu/CF-Workers-TEXT2KV](https://github.com/cmliu/CF-Workers-TEXT2KV) for providing crucial support for the implementation of this project.
- Thanks to community members for their feedback and suggestions, which help us continuously improve and optimize the project

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=amo0114/bestip-tools&type=Date)](https://star-history.com/#amo0114/bestip-tools&Date)
