Tasks and solutions

```php
/* 
* Валидатор запросов в ларке работает коряво для некоторых svg файлов, по причине отсутствия в них '<?xml' тега.
* Данная функция добавляет его в начало файла, если такогового нет 
*/

function insertXmlDeclarationToSvgFileIfItMissed()
    {
        /** @var UploadedFile $file */
        $file = $this->file('icon_upload');

        if ($file
            && $file->isValid()
            && $file->getClientOriginalExtension() === 'svg'
            && $file->guessExtension() !== 'svg') {
            try {
                $content = \File::get($file->getRealPath());

                if (!str_contains($content, '<?xml')) {
                    \File::prepend($file->getRealPath(), '<?xml version="1.0" encoding="UTF-8"?>');
                }

            } catch (\Exception $e) {
            }
        }
    }
`

