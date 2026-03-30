# W25_FLASH_FREERTOS
A W25X40 Flash SPI memory driver written for FreeRTOS on STM32. The driver handles the SPI mutex and allows the execution of other tasks while a write/read is in progress through a semaphore.

> [!NOTE]
> The driver _COULD_ be compatible with W25Qxx FLASH memory chips, but it's not guaranteed, as instruction codes may vary. Please check the datasheet and change the `w25.h` file accordingly.

## Usage checklist
### FreeRTOS setup
- Create a task. *Make sure the task's stack size is big enough for any eventual write/read buffers*
- Create a binary semaphore
- Create a mutex
### CubeMX setup
- Enable SPI as **Full-Duplex Master**
- Make sure SPI global interrupt is *enabled* in the SPI page, NVIC settings![[Pasted image 20260308001104.png]]
- Enable DMA for SPI RX *and* TX![[Pasted image 20260308001158.png]]
- Make sure that in the NVIC page, SPI global interrupt is *enabled*
### Code setup
In the  `w25.h` file, set `spiSemaphore`, `flashMutex` and `FLASH_SPI_HANDLE` to the names given to the semaphore, mutex and SPI handle. For example:
```
#define spiSemaphore flashSPISemaphoreHandle
#define flashMutex FlashMutexHandle
#define FLASH_SPI_HANDLE hspi2
```
You can also define `FLASH_SPI_HANDLE` in a separate file (for example, to use with other drivers) and then import it in `w25.c`.

Create the callbacks for the semaphore. ***If this is not done, the driver won't work***!
```
void HAL_SPI_TxCpltCallback(SPI_HandleTypeDef *hspi) {
	if (hspi->Instance == FLASH_SPI_HANDLE.Instance)
		osSemaphoreRelease(spiSemaphore);
}
void HAL_SPI_RxCpltCallback(SPI_HandleTypeDef *hspi) {
	if (hspi->Instance == FLASH_SPI_HANDLE.Instance)
		osSemaphoreRelease(spiSemaphore);
}
```
In the Flash task, use this code to initialize the driver, to be run once:
```
if (W25_Init(&w25info) != W25_OK)
{
	// something went wrong
	osDelay(osWaitForever);
}
```
This makes sure that the memory chip is working properly by checking its JEDEC ID and gets the last used memory address. If `W25_Init` is never called, `W25_Append` and `W25_ReadLast` cannot be used. If they are used anyway, undefined behavior will occur.

---
## Driver functions

> [!NOTE]
> **!!! It is highly recommended to use W25_Append/W25_ReadLast to write and read data to the chip, since it formats the memory for easier use in a sequential way !!!** This way it's easier to keep track of the latest data written and keeps down the memory cell wear level.

### W25_Append
Appends data from the beginning of the memory (0x0 address). Arguments:
- `uint16_t save_id`: the ID of the data to be written
- `uint8_t *data`: pointer to the data buffer
- `uint32_t size`: amount of bytes to be written

Returns:
- `W25_FULL` if the memory is full, so no operation is done
- `W25_OK` if data was written successfully
### W25_ReadLast
Reads the last appended data from the beginning of the memory (0x0), with the matching ID. Arguments:
- `uint16_t save_id`: the ID of the data to be read
- `uint8_t *data`: pointer to the data buffer
- `uint32_t size`: amount of bytes to be read

Returns:
- `W25_EMPTY` if memory is empty
- `W25_SIZE_MISMATCH` if the requested size is different than the data size on memory, so no operation is done
- `W25_NOT_FOUND` if data with the specified ID is not found
- `W25_OK` if data was read successfully

### W25_EraseSector
Erases the specified sector (4KB). Arguments:
- `uint8_t sector_index`: index of the sector to be erased, starts from 0

### W25_EraseBlock64KB
Erases the specified block (64KB). Arguments:
- `uint8_t block_index `: index of the block to be erased, starts from 0

### W25_EraseChip
Erases the whole chip.
